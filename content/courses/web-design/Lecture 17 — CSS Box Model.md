---
title: Lecture 17 — CSS Box Model
weight: 17
Instructor: Laksh Budhrani
---
# Lecture 17 — CSS Box Model
Instructor: **Laksh Budhrani**

---

## Objectives

By the end of this lesson, you will be able to:

1. Understand the CSS Box Model.
2. Differentiate between `border`, `padding`, and `margin`.
3. Use these properties to create and organize webpage elements.
4. Center an element horizontally using `margin: auto`.

---

## Quick Recall: Previous Lectures Review

Let's quickly recall what we have learned so far!

| Tag / Property     | What It Does                      |
| :----------------- | :-------------------------------- |
| `<div>`            | Groups larger sections of content |
| `<span>`           | Groups a small part of text       |
| `background-color` | Changes the background color      |
| `font-family`      | Changes the font                  |
| `color`            | Changes the text color            |
| `font-size`        | Changes the text size             |
| `text-align`       | Aligns text horizontally          |
| `text-decoration`  | Adds or removes decorative lines  |
| `width`            | Controls the width of an element  |
| `height`           | Controls the height of an element |

---

## Objective 1 — Understanding the CSS Box Model

Every HTML element is treated as a rectangular box by the browser.

The CSS Box Model describes how these boxes are structured and how much space they occupy on a webpage.

![CSS Box Model Diagram](/images/css_box_model.png)

The Box Model consists of four parts:

1. **Content:** The actual text, image, or other content inside an element.
2. **Padding:** The space between the content and the border.
3. **Border:** The line surrounding the content and padding.
4. **Margin:** The space outside the border, separating an element from other elements.

---

## Objective 2 — CSS Box Model Properties

### a) `border`

**What it does:** Adds a visible line around an HTML element.

**Basic Values:** Border thickness (`1px`, `2px`, `3px`), style (`solid`, `dashed`, `dotted`), and color (`black`, `red`, `blue`, etc.).

**Example:**

```css
div {
    border: 5px solid black;
}
```

Here:
- `2px` = Thickness of the border.
- `solid` = Style of the border.
- `black` = Color of the border.

![CSS Border Example](/images/css_border.png)

---

### b) `padding`

**What it does:** Adds space between the content and the border. It creates breathing room *inside* the element.

**Basic Values:** `10px`, `20px`, `30px`, `40px`, etc.

**Example:**

```css
div {
    padding: 40px;
}
```

Here, `40px` of space is added between the content and the border on all four sides.

![CSS Padding Example](/images/css_padding.png)

---

### c) `margin`

**What it does:** Adds space outside the border of an element. It creates distance between one element and another.

**Basic Values:** `10px`, `20px`, `30px`, `40px`, `auto`, etc.

**Example:**

```css
div {
    margin: 40px;
}
```

Here, `40px` of space is added outside the border on all four sides.

![CSS Margin Example](/images/css_margin.png)

### Centering an Element Using Margin

We can use `margin: 0 auto;` to center an element horizontally.

```css
div {
    width: 300px;
    margin: 0 auto;
}
```

Here:
- `0` = No extra margin at the top and bottom.
- `auto` = Automatically distributes the left and right margins equally.

**Remember:** The element needs a specified width for this centering method to work as expected.

![CSS Margin Auto Example](/images/css_margin_auto.png)

---

## Guided Activity — JP2 Happenings!

### The Story

Sahil wants to create a **JP2 Happenings** section on the school website to highlight upcoming school events.

Let's help him showcase the **School Open House** and **Christmas Concert**!

### HTML Starter Template

Open your existing `jp2_website.html` file.

```html
<!DOCTYPE html>
<html>

<head>
    <title>JP2 Happenings</title>
</head>

<body>

</body>

</html>
```

### Your Task

Create two event cards using `<div>` containers and style them using the Box Model properties!

![JP2 Happenings Website](/images/jp2_happenings.png)

---

## Independent Activity — Expand Your Favorite Website!

Open your existing `favorite_website.html` file.

### Your Task

Create a **Fun Facts** section featuring three interesting facts about your chosen person, singer, actor, movie, TV series, or sports team.

Use the Box Model properties to style your section.

**CSS Requirements:**

1. Use `border` to create an outline around your section.
2. Use `padding` to create space inside your section.
3. Use `margin` to create space outside your section.
4. Use `margin: 0 auto;` to center your section horizontally.

![Favorite Website Example](/images/favorite_css_website_day4.png)

---

## Summary: CSS Box Model Properties Learned Today

| Property | What It Does |
| :--- | :--- |
| `border` | Adds an outline around an element |
| `padding` | Adds space inside the border |
| `margin` | Adds space outside the border |

---