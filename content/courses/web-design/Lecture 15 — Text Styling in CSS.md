---
title: Lecture 15— Text Styling in CSS
weight: 15
Instructor: Laksh Budhrani
---
# Lecture 15 — Text Styling in CSS
Instructor: **Laksh Budhrani**

---

## Objectives

By the end of this lesson, you will be able to:

1. Use `text-align` to align text on a webpage.
2. Use `text-decoration` to add or remove decorations from text.
3. Combine CSS properties to create a well-styled webpage.

---

## Quick Recall: Lecture 14 Review

Before we begin, let's quickly recall the four CSS properties we learned in our previous class!

| Property | What It Does |
| :--- | :--- |
| `background-color` | Changes the background color |
| `font-family` | Changes the font |
| `color` | Changes the text color |
| `font-size` | Changes the text size |

---

## Objective 1 — Text Alignment (`text-align`)

**What it does:** Controls the horizontal alignment of text inside an HTML element.

**Basic Values:**

- `left` — Aligns text to the left.
- `center` — Aligns text to the center.
- `right` — Aligns text to the right.
- `justify` — Aligns text evenly along both left and right sides.

**Example:**

```css
h1 {
    text-align: center;
}
```

![Text Align Example](/images/css_text_align.png)

---

## Objective 2 — Text Decoration (`text-decoration`)

**What it does:** Adds or removes decorative lines from text.

**Basic Values:**

- `underline` — Adds a line below the text.
- `overline` — Adds a line above the text.
- `line-through` — Draws a line through the text.
- `none` — Removes text decoration.

**Example:**

```css
h1 {
    text-decoration: underline;
}
```

![Text Decoration Example](/images/css_text_decoration.png)

---

## Guided Activity — SHIELD Values of JP2

### The Story

Sahil's John Paul II Catholic School website is coming along nicely! Now, he wants to highlight the school's six core values, known as **SHIELD**.

Let's help him organize and style these values using our new CSS properties!

### HTML Starter Template

Open your existing `jp2_website.html` file.

```html
<!DOCTYPE html>
<html>

<head>
    <title>JP2 Shield Values</title>
</head>

<body>

</body>

</html>
```

### Your Task

Create a new section titled **Our SHIELD Values** and include all six school values:

1. **S — Service:** Love and serve God by loving and serving others.
2. **H — Holiness:** Grow closer to God through prayer, sacrifice, and love.
3. **I — Integrity:** Speak the truth, make good choices, and keep promises.
4. **E — Excellence:** Always strive to do your best.
5. **L — Leadership:** Become courageous Christian leaders.
6. **D — Discipleship:** Follow Jesus Christ and grow in faith.

Use the CSS properties learned in Lecture 1 and today's class to style your webpage.

![JP2 SHIELD Values Website](/images/jp2_shield_values.png)

---

## Independent Activity — Expand Your Favorite Website!

Now it's your turn! Open your existing `favorite_website.html` file from the previous class.

Let's add some more information about your chosen person, character, singer, band, movie, or TV series.

### Your Task

Expand your existing website by adding the following sections:

1. **About:** Write a short introduction about your chosen person or topic.
2. **Background:** Include some basic information about them (e.g., birthplace, early life, or origin).
3. **Achievements:** Mention at least two achievements, popular works, or important milestones.
4. **Interesting Facts:** Include at least two interesting facts.

Use the CSS properties learned in Lectures 1 and 2 to style your webpage.

**CSS Requirements:**

1. Use `text-align` at least twice.
2. Use `text-decoration` at least twice.
3. Use at least two CSS properties from Lecture 1.

![Favorite Website Example](/images/favorite_css_website_day2.png)

---

## Summary: CSS Properties Learned Today

| Property | What It Does | Basic Values |
| :--- | :--- | :--- |
| `text-align` | Aligns text horizontally | `left`, `center`, `right`, `justify` |
| `text-decoration` | Adds or removes decorative lines | `underline`, `overline`, `line-through`, `none` |

---