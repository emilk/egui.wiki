If you are looking for integration libraries, see <https://github.com/emilk/egui#integrations> and [[3rd-party-integrations]].

<!-- TODO: More detailed descriptions for a lot of these crates -->
### Widgets
| Name | Description |
|------|-------------|
| [egui_commonmark](https://crates.io/crates/egui_commonmark) | A viewer for CommonMark (a Markdown dialect). |
| [egui_dnd](https://crates.io/crates/egui_dnd) | Drag-and-drop library. |
| [egui_form](https://crates.io/crates/egui_form) | Form validation and a form field widget for egui |
| [egui_json_tree](https://crates.io/crates/egui_json_tree) | An interactive JSON tree visualization library for egui, with search and highlight functionality. |
| [egui_plot](https://github.com/emilk/egui_plot) | 2D plotting / graphing |
| [egui_pull_to_refresh](https://crates.io/crates/egui_pull_to_refresh) | Wrapping widget adding "pull down to refresh" functionality to it's contents. |
| [egui_table](https://github.com/rerun-io/egui_table) | A powerful table layout |
| [egui-data-table](https://crates.io/crates/egui-data-table) | Data table, a table with editable cells, cell selection, copy/paste, insert/delete, etc. |
| [egui-table-filter](https://github.com/thomasnield/egui-table-filter/tree/main) | An Excel-like table filter for the Table Builder |
| [walkers](https://crates.io/crates/walkers) | A slippy maps widget supporting OpenStreetMap, mapbox, and compatible tile servers. |
| [egui_double_slider](https://crates.io/crates/egui_double_slider) | A double slider (two-handed) widget for egui. |
| [egui-multiselect](https://crates.io/crates/egui-multiselect)| Multiselect widget for egui.|
| [egui-circular-progress-bar](https://crates.io/crates/egui-circular-progress-bar)| Circular Progress Bar Widget for egui.|
| [egui-shadcn](https://github.com/FerrisMind/shadcn-rs) ([crates.io](https://crates.io/crates/egui-shadcn)) | Shadcn/ui-inspired minimalist component library |
| [lumina-video](https://github.com/lumina-video/lumina-video/) | Zero-copy hardware-accelerated video player Android, Linux, MacOS, Web |                                                                                                             
| [egui-jxl](https://crates.io/crates/egui-jxl) | A progressive JPEG XL (.jxl) image loader and rendering widget. |
| [egui_pie_menu](https://github.com/Deuracell/egui_pie_menu/tree/main) | A pie menu (radial) system, heavily inspired by Blender. |
| [egui-charts](https://github.com/userFRM/egui-charts) ([demo](https://userfrm.github.io/egui-charts/demo/)) | Financial charting widget: candlesticks and other chart types, studies, drawing tools, order flow and replay, fed with your own historical and streaming data. |

### Containers
| Name | Description |
|------|-------------|
| [egui_dock](https://crates.io/crates/egui_dock) | Tabs and docking support. |
| [egui_taffy](https://crates.io/crates/egui_taffy) | Flexible egui layout library that supports CSS Block, Flexbox, Grid layouts. |
| [egui_flex](https://crates.io/crates/egui_flex) | Flex layout for egui. |
| [egui_tiles](https://github.com/rerun-io/egui_tiles) | Tabs, grids, and docking support. |
| [egui_infinite_scroll](https://crates.io/crates/egui_infinite_scroll) | Scrollable widget with that supports loading items of varying heights, from the top or bottom of the list. |
| [egui_virtual_list](https://crates.io/crates/egui_virtual_list) | Virtual list widget with extra features (varying heights, caching, custom layouts, adding items without changing scroll position). |

### Pre-Built Windows
| Name | Description |
|------|-------------|
| [egui-file-dialog](https://crates.io/crates/egui-file-dialog) | Provides an easy-to-use and customizable file dialog (a.k.a. file explorer, file picker) directly in egui. |
| [egui_file](https://crates.io/crates/egui_file) | File dialog window (a.k.a. file picker) for egui. |
| [egui_logger](https://crates.io/crates/egui_logger) | Adds a display for the `log` crate in `egui`. |
| [egui_modal](https://github.com/n00kii/egui-modal) | Adds modal dialogs to egui. |
| [egui_code_editor](https://github.com/p4ymak/egui_code_editor) | A code editor with syntax highlighting and numbered lines. |

<!-- TODO: Better name for this -->
### Other Visible Additions
| Name | Description |
|------|-------------|
| [egui-gizmo](https://crates.io/crates/egui-gizmo) | 3D object transformation gizmo. |
| [egui-notify](https://crates.io/crates/egui-notify) | Simple notifications library. |
| [egui-toast](https://crates.io/crates/egui-toast) | Customizable toast notifications. |
| [egui_cable](https://crates.io/crates/egui_cable) | A generic and extensible data-oriented widget for connecting ports by cables. |
| [egui_node_graph](https://crates.io/crates/egui_node_graph) | (inactive) A featureful, customizable library to create node graphs. |
| [iconflow](https://crates.io/crates/iconflow) | 🎨 Unified icon library with 10+ embedded icon packs (Bootstrap, Heroicons, Phosphor, Lucide, Tabler and more). Type-safe API with zero runtime overhead. |

### Functionality
| Name | Description |
|------|-------------|
| [EguiStruct](https://crates.io/crates/egui_struct) | Rust derive macro that creates egui UI's from arbitrary structs and enums. |
| [egui_hotkey](https://crates.io/crates/egui_hotkey) | Simple hotkey library. |
| [egui_inspect](https://crates.io/crates/egui_inspect) | Adds rust helper macros to automatically generate boilerplate code to inspect structures. |
| [egui_router](https://crates.io/crates/egui_router) | SPA router for egui with support for customizable page transitions and sharable urls. |
| [egui_hooks](https://crates.io/crates/egui_hooks) | React-like hooks for egui |
| [egui-async](https://crates.io/crates/egui-async) | Batteries-included methods for async tasks, and binding async results to your UI |
| [egui_layout_job_macro](https://crates.io/crates/egui_layout_job_macro) | Macros for `LayoutJob` and `TextFormat` |


### Theming
| Name | Description |
|------|-------------|
| [catppuccin-egui](https://crates.io/crates/catppuccin-egui) | Soothing pastel theme for egui. |
| [egui-theme](https://crates.io/crates/egui-theme) | Serialize and store style and font data between applications. |
| [egui-stylist](https://github.com/jacobsky/egui-stylist) | (inactive) Embeddable theme editor. [Active fork](https://github.com/EmbarkStudios/egui-stylist/)|
| [egui-fontcfg](https://github.com/crumblingstatue/egui-fontcfg) | Simple UI to edit egui font data, and add user fonts |
| [egui_colors](https://crates.io/crates/egui_colors) | Color styling toolkit for egui. |
| [twill](https://github.com/FerrisMind/twill) | Idiomatic Rust styling library inspired by Tailwind for Native GUI (egui/iced) |
| [modern-egui](https://github.com/marc0x71/modern-egui) ([crates.io](https://crates.io/crates/modern-egui)) | A modern theme and UI helpers (typography, spacing, buttons) for egui. |

### Other Lists
| Name | Description |
|------|-------------|
| [hello_egui](https://crates.io/crates/hello_egui) | A collection of useful egui crates crated by lucasmerlin while building HelloPaint.