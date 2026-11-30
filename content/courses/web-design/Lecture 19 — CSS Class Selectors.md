---
title: Lecture 19 — CSS Class Selectors
weight: 20
Instructor: Laksh Budhrani
---
# Lecture 19 — CSS Class Selectors
Instructor: **Laksh Budhrani**

---

## Objectives

By the end of this lesson, you will be able to:

1. Understand the purpose of CSS class selectors.
2. Assign classes to HTML elements.
3. Use the same class to style multiple elements.
4. Use different classes to apply different styles to elements.

---

## Quick Recall: Previous Lectures Review

Let's quickly recall what we have learned so far!

### HTML Tags

| Tag             | What It Does                      |
| :-------------- | :-------------------------------- |
| `<div>`         | Groups larger sections of content |
| `<span>`        | Groups a small part of text       |

### CSS Properties

| Property           | What It Does                       |
| :----------------- | :--------------------------------- |
| `background-color` | Changes the background color       |
| `font-family`      | Changes the font                   |
| `color`            | Changes the text color             |
| `font-size`        | Changes the text size              |
| `text-align`       | Aligns text horizontally           |
| `text-decoration`  | Adds or removes decorative lines   |
| `width`            | Controls the width of an element   |
| `height`           | Controls the height of an element  |
| `border`           | Adds an outline around an element  |
| `padding`          | Adds space inside the border       |
| `margin`           | Adds space outside the border      |
| `display`          | Controls how elements are arranged |

---

## Objective 1 — Understanding Class Selectors

So far, we have used HTML tags as CSS selectors.

For example:

```css
p {
    color: blue;
}
```

This applies the styling to **all `<p>` elements** on the webpage.

But what happens when we want to style only specific elements instead of every element of the same type?

This is where **class selectors** are useful!

**What it does:** A class selector allows us to select and style specific HTML elements based on their class name.

A class selector begins with a **period (`.`)** followed by the class name.

**Example:**

```html
<p class="important">Important Message!</p>
<p>Regular Message</p>
```

```css
.important {
    background-color: yellow;
}
```

![CSS Class Selector Example](/images/css_class_selector.png)

---

## Objective 2 — Assigning Classes to HTML Elements

We assign a class to an HTML element using the `class` attribute.

For example:

```html
<div class="highlight">
    Special Announcement!
</div>
```

Here:
- `class="highlight"` assigns the class named `highlight` to the `<div>`.
- `.highlight` in CSS selects that element and applies the styling.

**Remember:**
- In HTML, we write `class="highlight"`.
- In CSS, we write `.highlight`.
- The period (`.`) is used only in the CSS selector.

---

## Objective 3 — Using the Same Class for Multiple Elements

One of the biggest advantages of classes is that we can apply the same styling to multiple elements.

**Example:**

```html
<div class="card">First Card</div>
<div class="card">Second Card</div>
<div class="card">Third Card</div>
```

```css
.card {
    background-color: lightblue;
    border: 2px solid blue;
    width: 150px;
    height: 80px;
    padding: 10px;
}
```

All three `<div>` elements have the same class. The `.card` selector applies the same styling to all three!

![Same Class Example](/images/css_same_class.png)

---

## Objective 4 — Using Different Classes for Different Elements

We can also create different classes when elements need different styles.

**Example:**

```html
<div class="card">First Card</div>

<div class="notice">
    Important Notice!
</div>
```

```css
.card {
    background-color: lightblue;
    border: 2px solid blue;
}

.notice {
    background-color: lightyellow;
    border: 2px solid orange;
}
```

Here:
- `.card` styles the first element.
- `.notice` styles the second element.

Even though both elements are `<div>` tags, they have different styles because they belong to different classes.

![Different Classes Example](/images/css_different_classes.png)

**Remember:** A class selector allows us to style specific groups of elements independently.

---

## Guided Activity — JP2 Academic Departments!

### The Story

Let's improve our JP2 Academic Departments webpage!

We already created three department cards in the previous lecture. Now, we want to give all three cards the same styling and add a separate announcement section.

### Your Task

Open your existing `jp2_website.html` file.

1. Assign the same class to all three department containers.
2. Create a class selector to style the three departments.
3. Add another `<div>` for an important announcement.
4. Assign it a different class and style it separately.

![JP2 Academic Departments Class Example](/images/jp2_departments.png)

---

## Independent Activity — What Makes Taylor Swift Special?

Open your existing `favorite_website.html` file.

### Your Task

Create three cards highlighting the following:

1. **Storytelling** — She turns personal experiences into songs that connect with listeners.
2. **Creativity** — She explores different musical styles and creates memorable albums.
3. **Connection with Fans** — Her music brings fans together through concerts and shared experiences.

Also, add a separate **Fun Fact** section about Taylor Swift.

**CSS Requirements:**

1. Assign the same class to all three cards.
2. Use a class selector to style the three cards.
3. Use `display: inline-block` to place the cards next to each other.
4. Assign a different class to the Fun Fact section.
5. Use different styling for the Fun Fact section.

![Taylor Swift Class Selector Example](/images/favorite_css_website_day6.png)

---

## Summary: CSS Class Selectors Learned Today

| Concept | What It Does |
| :--- | :--- |
| `class` attribute | Assigns a class name to an HTML element |
| `.card` | Selects all elements assigned the `card` class |
| `.notice` | Selects all elements assigned the `notice` class |

**Remember:** We use class selectors to style specific groups of elements instead of applying the same styling to every element of a particular HTML tag.

---