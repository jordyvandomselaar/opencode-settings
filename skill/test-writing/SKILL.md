---
name: test-writing
description: Write tests with both negative pre-action assertions and positive post-action assertions.
compatibility: opencode
metadata:
  audience: developers
  workflow: testing
---

# Test Writing

Create tests that validate behavior before and after the action under test.

## What I do

- Require negative assertions before the action
- Require positive assertions after the action
- Encourage clear arrange/act/assert structure

## When to use me

Use this when writing or updating tests to ensure pre-action state is explicitly validated.

## Core rule

When adding a post-action assertion, add the corresponding negative assertion before the action occurs.

## Example

If asserting an onClick handler is called after clicking a button, also assert it has not been called before the click.

```
const onClick = vi.fn()
render(<Button onClick={onClick} />)
expect(onClick).not.toHaveBeenCalled()
await user.click(screen.getByRole("button"))
expect(onClick).toHaveBeenCalled()
```
