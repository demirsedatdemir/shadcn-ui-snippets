# shadcn/ui snippets

Easily import and use shadcn/ui components in your project with this snippet extension.

## Features

This extension provides snippets to easily add shadcn/ui components to your project. Simply type `cn` or `shadcn` in your jsx/tsx files to see a list of all available components.

![shadcn-ui-snippets-example](https://raw.githubusercontent.com/nrjdalal/shadcn-ui-snippets/main/src/images/usage.jpg)

## How it works

| Snippet | Description |
| --- | --- |
| `cn-help` | How to use shadcn/ui snippets |
| `cni-[component]` | Adds imports for the component |
| `cnx-[component]` | Adds jsx/tsx code for the component (Base UI) |
| `cnxr-[component]` | Adds the Radix variant, where it differs from Base UI |
| `cns-[component]` | Adds state / data used by the usage snippet |
| `cnp-[component]` | Adds page-based components (like form) |

Every `cn*-` prefix also has a long form: `shadcn-i-`, `shadcn-x-`, `shadcn-xr-`, `shadcn-s-`, `shadcn-page-`.

## Base UI and Radix

Since July 2026, [Base UI is the default](https://ui.shadcn.com/docs/changelog) component library in shadcn/ui, so `cnx-[component]` follows the Base UI docs (for example `render={<Button />}` instead of `asChild`).

Most components are written the same way for both libraries. Where they differ, use the Radix variant: `cnxr-accordion`, `cnxr-alert-dialog`, `cnxr-breadcrumb`, `cnxr-drawer`, `cnxr-dropdown-menu`, `cnxr-popover`, `cnxr-date-picker`, `cnxr-select`.

## Usage

### 1. Importing and Using Components

For example, for the `Alert` component:

- Type `cni-alert` to add import statements
- Type `cnx-alert` to add component usage code

> Similarly, for any other component, use `cni-[component]` to import and `cnx-[component]` to use.

```tsx
// cni-alert
import {
  Alert,
  AlertAction,
  AlertDescription,
  AlertTitle,
} from "@/components/ui/alert"

// cnx-alert
<Alert>
  <InfoIcon />
  <AlertTitle>Heads up!</AlertTitle>
  <AlertDescription>
    You can add components and dependencies to your app using the cli.
  </AlertDescription>
  <AlertAction>
    <Button variant="outline">Enable</Button>
  </AlertAction>
</Alert>
```

### 2. Page-Based Components

> Some components are page-specific and can be imported using `cnp-[component]`.

```tsx
// cnp-form
"use client"

import { zodResolver } from "@hookform/resolvers/zod"
import { Controller, useForm } from "react-hook-form"
import * as z from "zod"

import { Button } from "@/components/ui/button"
import {
  Field,
  FieldDescription,
  FieldError,
  FieldGroup,
  FieldLabel,
} from "@/components/ui/field"
import { Input } from "@/components/ui/input"

const formSchema = z.object({
  username: z.string().min(2, "Username must be at least 2 characters."),
})

export default function Page() {
  const form = useForm<z.infer<typeof formSchema>>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      username: "",
    },
  })

  function onSubmit(data: z.infer<typeof formSchema>) {
    console.log(data)
  }

  return (
    <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-5 p-5">
      <FieldGroup>
        <Controller
          name="username"
          control={form.control}
          render={({ field, fieldState }) => (
            <Field data-invalid={fieldState.invalid}>
              <FieldLabel htmlFor={field.name}>Username</FieldLabel>
              <Input
                {...field}
                id={field.name}
                aria-invalid={fieldState.invalid}
                placeholder="shadcn"
                autoComplete="off"
              />
              <FieldDescription>
                This is your public display name.
              </FieldDescription>
              {fieldState.invalid && <FieldError errors={[fieldState.error]} />}
            </Field>
          )}
        />
      </FieldGroup>
      <Button type="submit">Submit</Button>
    </form>
  )
}
```

The previous `<Form />`-based page is still available as `cnp-form-legacy`.

## Supported Components

Up to date with shadcn/ui as of December 2026 (CLI `shadcn@4.24`).

- Accordion
- Alert
- Alert Dialog
- Aspect Ratio
- Attachment (NEW)
- Avatar
- Badge
- Breadcrumb
- Bubble (NEW)
- Button
- Button Group
- Calendar
- Card
- Carousel
- Chart (NEW)
- Checkbox
- Code Block (NEW)
- Collapsible
- Combobox
- Command
- Context Menu
- Date Picker
- Dialog
- Direction (NEW)
- Drawer
- Dropdown Menu
- Empty
- Field
- Form (legacy)
- Hover Card
- Input
- Input Group
- Input OTP
- Item
- Kbd
- Label
- Marker (NEW)
- Menubar
- Message (NEW)
- Message Scroller (NEW)
- Native Select (NEW)
- Navigation Menu
- Pagination
- Popover
- Progress
- Questionnaire (NEW)
- Radio Group
- Resizable
- Scroll Area
- Select
- Separator
- Sheet
- Sidebar (NEW)
- Skeleton
- Slider
- Sonner Toast
- Sonner Toaster
- Spinner
- Switch
- Table
- Tabs
- Textarea
- Toast
- Toaster (NEW)
- Toggle
- Toggle Group
- Tooltip
- Trace (NEW)

## Installation

1. Open Cursor IDE or VS Code
2. Go to Extensions panel
3. Search for "shadcn/ui snippets"
4. Click Install

## Source

This extension is inspired by the [shadcn-ui-snippets](https://github.com/demirsedatdemir/shadcn-ui-snippets) project.

## License

MIT

## Important Note

This extension only provides snippets. To use shadcn/ui components, you must first install [shadcn/ui](https://ui.shadcn.com) in your project.
