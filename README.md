# shadcn/ui snippets

Easily import and use shadcn/ui components in your project with this snippet extension.

## Features

This extension provides snippets to easily add shadcn/ui components to your project. Simply type `cn` or `shadcn` in your jsx/tsx files to see a list of all available components.

![shadcn-ui-snippets-example](https://raw.githubusercontent.com/nrjdalal/shadcn-ui-snippets/main/src/images/usage.jpg)

## How it works

| Snippet           | Description                            |
| ----------------- | -------------------------------------- |
| `cn-help`         | How to use shadcn/ui snippets          |
| `cni-[component]` | Adds imports for the component         |
| `cnx-[component]` | Adds jsx/tsx code for the component    |
| `cnp-[component]` | Adds page-based components (like form) |

## Usage

### 1. Importing and Using Components

For example, for the `Alert` component:

- Type `cni-alert` to add import statements
- Type `cnx-alert` to add component usage code

> Similarly, for any other component, use `cni-[component]` to import and `cnx-[component]` to use.

```tsx
// cni-alert
import { Alert, AlertDescription, AlertTitle } from "@/components/ui/alert";

// cnx-alert
<Alert>
  <AlertTitle>Heads up!</AlertTitle>
  <AlertDescription>
    You can add components and dependencies to your app using the cli.
  </AlertDescription>
</Alert>;
```

### 2. Page-Based Components

> Some components are page-specific and can be imported using `cnp-[component]`.

```tsx
// cnp-form
"use client";

import { zodResolver } from "@hookform/resolvers/zod";
import { useForm } from "react-hook-form";
import * as z from "zod";

import { Button } from "@/components/ui/button";
import {
  Form,
  FormControl,
  FormDescription,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form";
import { Input } from "@/components/ui/input";

const formSchema = z.object({
  username: z.string().min(2, {
    message: "Username must be at least 2 characters.",
  }),
});

export default function Page() {
  const form = useForm<z.infer<typeof formSchema>>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      username: "",
    },
  });

  const onSubmit = (values: z.infer<typeof formSchema>) => {
    console.log(values);
  };

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-5 p-5">
        <FormField
          control={form.control}
          name="username"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Username</FormLabel>
              <FormControl>
                <Input placeholder="shadcn" {...field} />
              </FormControl>
              <FormDescription>
                This is your public display name.
              </FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />
        <Button type="submit">Submit</Button>
      </form>
    </Form>
  );
}
```

## Supported Components

- Accordion
- Alert Dialog
- Alert
- Aspect Ratio
- Avatar
- Badge
- Breadcrumb
- Button
- Button Group (NEW)
- Calendar
- Card
- Carousel
- Checkbox
- Collapsible
- Combobox
- Command
- Context Menu
- Date Picker
- Dialog
- Drawer
- Dropdown Menu
- Empty (NEW)
- Field (NEW)
- Form
- Hover Card
- Input
- Input Group (NEW)
- Input OTP
- Item (NEW)
- Kbd (NEW)
- Label
- Menubar
- Navigation Menu
- Pagination
- Popover
- Progress
- Radio Group
- Resizable
- Scroll Area
- Select
- Separator
- Sheet
- Skeleton
- Slider
- Sonner Toast
- Spinner (NEW)
- Switch
- Table
- Tabs
- Textarea
- Toast
- Toggle
- Toggle Group
- Tooltip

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
