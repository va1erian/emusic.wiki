# Declarative Forms (RON)

**Status:** proposal / design. Not implemented.

A plan for describing emusic's forms declaratively in
[RON](https://github.com/ron-rs/ron) so the repeated label + field layouts
(Properties, Database info, Tag editor, Settings, About) can be expressed as
data instead of hand-written widget construction and pixel placement.

Scope: **emusic only**, and only the layer emusic actually uses — the portable
`xui_core` widget layer (explicit `Rect`s + `apply_moves`), rendered by
`Win32Backend` on Windows and `WinitBackend` elsewhere. The IR is deliberately
emitter-agnostic, but this page describes the portable `xui-core` emitter.

## Why a form file

Today the Tag editor writes a `FIELDS: [&str; 10]` table and a `match` per field
(`dialogs/tag_editor.rs`), the Properties dialog loops over `Section`/`Field`
rows, and each view positions widgets by hand. A form file replaces that with a
single document per surface:

- one layout description instead of duplicated pixel arithmetic;
- field/row additions become data edits, not code edits;
- a foundation for a future form designer (see xui issue #16, "RAD/form-designer
  readiness", and `xui_core::property::Properties`).

## Constraints the design must honour

- **Closures are not serializable.** Every xui widget maps events to the app's
  `Msg` through a closure fixed at construction (`on_click`, `on_select`,
  `on_change`, …). A form file cannot name a closure, so events become **named
  bindings** resolved by one dispatcher.
- **No numeric control ids in the public API.** Identity is a string `Name`.
- **Virtual data models are app types.** `ListModel`/`TreeModel`/`GridModel`
  return borrowed or lazily-fetched data and are attached at runtime, not
  serialized.
- **Custom paint is arbitrary Rust** (`GridView::on_paint_tile`, per-cell
  painters). It needs a named escape hatch.
- **`xui-core` is dependency-light.** `serde`/`ron` must not become core
  dependencies.
- **`unsafe` only in `sys/`**; file-size limits (aim < 300 lines, hard 400).

## Architecture

A new workspace crate, `xui-form`, depending on `xui-core`:

```
crates/xui-form/
  doc/            FormDoc, Node, LayoutSpec, MenuSpec, Name, FormValue, validation
  binding.rs      FormEvent, EventKind, Dispatcher<M>, custom-factory registry
  runtime/        Form<M>: build orchestration, named typed handles, relayout
  emit/portable/  xui-core widget emitter + layout resolver (apply_moves)
  examples/ tests/
```

- **One backend-agnostic IR** (`FormDoc`) deserialized from RON and validated.
- **One emitter for emusic today** (`portable`), which turns the layout tree
  into `Rect`s with `xui_core::layout` (`Stack`/`Insets`/`Anchor`) and creates
  `xui_core::widget::*` values.
- **Retained-widget binding model**: RON declares widgets, layout and initial
  properties; one dispatcher maps `(id, event, value) → Msg`; the app reads and
  writes widgets **by name** in `update` and attaches models through a registry.
  No reactive dataflow engine.

## RON schema

```ron
(
    title: "Tag editor",
    size: (width: 520.0, height: 420.0),
    layout: Column(
        spacing: 8.0,
        margins: (12.0, 12.0, 12.0, 12.0),
        children: [
            Label(id: "heading", text: "Edit tags"),
            Row(spacing: 6.0, height: 26.0, children: [
                Label(text: "Title"),
                Edit(id: "title", fill: 1, on_change: "title_changed"),
            ]),
            Row(spacing: 6.0, height: 26.0, children: [
                Label(text: "Year"),
                Edit(id: "year", fill: 1, number_only: true, on_change: "year_changed"),
            ]),
            GroupBox(title: "Artwork", children: [
                Custom(id: "art", factory: "album_art"),
            ]),
            Row(children: [
                Spacer(),
                Button(id: "apply", text: "Apply", default: true, on_click: "apply"),
                Button(id: "revert", text: "Revert", on_click: "revert"),
                Button(id: "close", text: "Close", on_click: "close"),
            ]),
        ],
    ),
)
```

Rules:

- **`Name`** is a string newtype; the only identity the app sees. Duplicate or
  missing ids are validation errors.
- **`Length`** is `f32` in `Dip` (design units), converted once by the emitter.
- **Bindings** are strings: `on_click`, `on_change`, `on_toggle`, `on_select`,
  `on_activate`, `on_submit`, `on_context`, `on_moved`, `on_scroll`, `on_sort`.
- **Common node fields:** `id`, `visible`, `enabled`, `tooltip`, `tab_stop`,
  sizing (`fill(n)`, `fixed`, `width`, `height`, `min`, `anchor`).
- **Containers:** `Column`, `Row`, `Split`, `Tabs`, `Panel`, `Scroll`,
  `GroupBox`, `Spacer`, `Free { origin, anchor }`.
- **`Custom(id, factory)`** is the escape hatch: the app registers a factory by
  name; the form places the resulting portably-held widget/`Control` in the
  layout and returns its handle.
- **Lists/Trees/Grids** declare columns/options in RON; the model is attached at
  runtime (`form.list_mut("tracks").set_model(m)`). A static `items: [...]`
  seed is allowed.
- **Colours** deserialize from `"#RRGGBB"` or a theme `token: "accent"`, never
  literal RGB for themed parts (dark mode is first-class).
- `deny_unknown_fields` + `ron::de::SpannedError` give line/column diagnostics.

## Runtime model

```rust
// Build inside run_app's make closure.
let form = Form::build(ui, &doc, |ev: FormEvent| match (ev.id.as_str(), ev.event) {
    ("apply", Click)    => Some(Msg::Tag(TagMsg::Apply)),
    ("title_changed", Change) => Some(Msg::Tag(TagMsg::Field(Field::Title, ev.text.into()))),
    _ => None,
})?;
```

- **`Form<M>`** holds every built widget in typed maps, keyed by `Name`.
- **Typed handles:** `form.edit("title")`, `form.check("tls")`,
  `form.list_mut("tracks")`. Common operations (`set_visible`, `set_enabled`,
  `set_text`, `bounds`) go through a `Placed` trait; typed accessors return the
  concrete widget so builder-only features stay reachable.
- **Dynamic visibility / relayout:** `form.set_visible("warning", false)` marks
  and recomputes; `form.relayout()` re-resolves the layout tree and re-applies
  moves (and on `Event::Resize`/`DpiChanged`).
- **Menus / accelerators:** a `MenuSpec` builds the portable `Menu::bar` /
  `Menu::context`; item actions are binding names.
- **Windows:** `WindowDoc` supplies `title`/`size`/`decorations`/`backdrop`; the
  app decides main vs modal/secondary and wires `Msg` handling.

## Coverage of emusic surfaces

| Surface | Declarative fit |
|---|---|
| Properties dialog (`dialogs/properties.rs`) | label/value rows — direct |
| Database info (`dialogs/database_info.rs`) | label/value rows + buttons — direct |
| Tag editor (`dialogs/tag_editor.rs`) | field rows + validation message — direct; numeric error rows via `set_visible` |
| Settings / About (`views/settings/*`) | labels, `Button`, `ColorPicker`, `FlowText` runs — direct |
| Message dialogs | portable `Dialog::message`/`confirm` |
| Track table / Column browser / Navigator | declared columns + model attached in `update`; per-cell paint via `Custom` |
| TopBar transport / MaterialStatusBar | dedicated kinds; per-item ids as `Name`s |
| Album grid / visualizer / search popup | `Custom(factory)` — stays imperative |

## Validation, testing, docs

- `tests/ron_roundtrip.rs`: round-trip a corpus, including error cases.
- `tests/validate.rs`: duplicate id, unknown binding, unsupported kind, illegal
  nesting — assert on spans.
- `tests/form_portable.rs`: build on `xui_canvas::OffscreenBackend` and assert
  recorded nodes/moves.
- `examples/`: a portable Properties-dialog and Tag-editor form driven by `.ron`
  files, with the `XUI_DEMO_AUTOCLOSE_MS` hook.
- `docs/` + umbrella `form` feature; per AGENTS, every new control/message is
  exercised in the demo and tested.

## Milestones

1. **IR + RON + validation** — types, serde, `FormError` with spans, tests.
2. **Portable emitter + runtime** — widgets, layout resolver, handles,
   dispatcher, `Custom` registry, `set_visible`/`relayout`.
3. **Bindings polish** — typed handles, `FormValue`, model attach, menus,
   tooltips, `WindowDoc`s.
4. **Adopt in emusic** — rebuild the Properties, Database-info and Tag-editor
   dialogs from RON; measure against the hand-written versions.
5. **Docs + hardening** — `docs/forms.md`, examples, diagnostics coverage.

## Risks

- **Layout resolver is new code** (xui-core has no layout tree). Keep it pure
  arithmetic over `Stack`/`Dock`/`Anchor`, unit- and property-tested.
- **Construction-time closures** (`row_painter`, `on_paint_tile`, `TreeModel`)
  are solved only by the `Custom` factory / named-decorator registry; document
  as the escape hatch, not modelled in RON.
- **Property coverage gaps** in `xui_core::property` (no `Color` variant, no
  per-part `StatusBar` text) may need small additive changes for a future
  designer.
- Adding `serde`/`ron` must stay confined to the `xui-form` crate.

See also: [macOS Port](macOS-Port).
