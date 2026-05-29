# LaundryMart – Login Page

A split-layout login page for a laundry service, built with plain HTML and CSS using Flexbox.

## Files

| File         | Purpose                                  |
|--------------|------------------------------------------|
| `index.html` | Page structure (left image + right form) |
| `style.css`  | All styles using Flexbox                 |

## How to Run

1. Put both files in the **same folder**
2. Open `index.html` in any browser — done!

No build tools, no frameworks, no dependencies.

## Flexbox Concepts Used

| Property                  | Where Used                                           |
|---------------------------|------------------------------------------------------|
| `display: flex`           | `.container`, `.right-section`, `.form-box`, `.input-group` |
| `justify-content: center` | Centre card horizontally in `.container`             |
| `align-items: center`     | Centre card vertically in `.container`               |
| `flex-direction: column`  | Stack form fields vertically in `.form-box`          |
| `justify-content: flex-end` | Push "Forgot Password" link to the right           |
| `gap`                     | Spacing between flex children without margins        |
| `height: 100vh`           | Full viewport height container                       |

## Key Rules Followed

- **No margin/padding used for centering** — Flexbox handles all centering
- **Flexbox used throughout** — container layout, form layout, input groups
- Split layout: blue image panel on left, light form panel on right
- Inputs have `:focus` states, button has `:hover` and `:active` states