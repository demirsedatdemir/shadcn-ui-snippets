# Change Log

## [2.0.0] - 2026-12-05

Updated to the current shadcn/ui docs (CLI `shadcn@4.24`).

### Changed
- `cnx-*` usage snippets now follow Base UI, the shadcn/ui default since July 2026 (`render={<Button />}` instead of `asChild`, `Accordion defaultValue={[...]}`, `Select items={...}`)
- All import and usage snippets refreshed from the current docs (e.g. `AlertAction`, `CardAction`, `PopoverHeader`, `MenubarGroup`, `ButtonGroupSeparator`)
- `cni-combobox` / `cnx-combobox` use the dedicated `Combobox` component instead of Popover + Command
- `cni-toast` / `cnx-toast` use the new Base UI toast (`toast.add(...)`); the removed `@/components/ui/toaster` import is gone
- `cnp-form` uses React Hook Form `Controller` + `Field`; the old page is now `cnp-form-legacy`
- Resizable snippets use `orientation` instead of `direction`
- Documentation links point to the new docs URLs

### Added
- Radix variants where the API differs: `cnxr-accordion`, `cnxr-alert-dialog`, `cnxr-breadcrumb`, `cnxr-date-picker`, `cnxr-drawer`, `cnxr-dropdown-menu`, `cnxr-popover`, `cnxr-select`
- New components: Attachment, Bubble, Chart, Code Block, Direction, Marker, Message, Message Scroller, Native Select, Questionnaire, Sidebar, Trace
- `cni-toaster` / `cnx-toaster`, `cnx-field-controller`, `cnx-sidebar-provider`, `cnx-trace-collapsible`, `cns-select`, `cns-chart`, `cns-questionnaire`

### Fixed
- `$` in snippet bodies (e.g. `$250.00` in the table snippet) was swallowed as a tab stop
- Broken `cns-calendar` state snippet
- `cnx-input-group-button` and `cnx-empty-media` used components that do not exist
- `Separator` snippet name typo

### Deprecated
- `<Form />` snippets (`cni-form`, `cnx-*-formfield`, `cnz-date-picker`) are kept for existing projects but marked as legacy

## [1.1.0] - 2025-10-13

### Added
- Spinner, Kbd, Button Group, Input Group, Field, Item and Empty components

## [1.0.0] - 2025-10-13

### Added
- Initial release of shadcn/ui snippets
- Import snippets for all shadcn/ui components (cni-*)
- Usage snippets for all shadcn/ui components (cnx-*)
- Page-based snippets (cnp-*)
- Help snippets (cn-help, shadcn-help)
- Support for JavaScript React and TypeScript React files

### Included Components
- All major shadcn/ui components including:
  - Accordion, Alert, Button, Card, Dialog, Form, Input, Select, Table, and many more
  - Over 40+ components with import and usage snippets
