# HTML5 Best Practices Guide

This document outlines the essential best practices for writing clean, maintainable, secure, and readable HTML5 code. These guidelines cover commenting, indentation, readability, and security considerations.

---

## 1. Comments

### Purpose of Comments
- **Documentation**: Explain what specific sections of code do, especially for complex structures
- **Debugging**: Temporarily disable code sections during testing without deleting them
- **Organization**: Separate different sections of your HTML document for easier navigation

### Comment Syntax
```html
<!-- This is a single-line comment -->

<!-- 
This is a multi-line comment
that spans multiple lines
-->
```

### Best Practices for Comments

#### Be Clear and Concise
Comments should be brief but informative. Avoid lengthy explanations.

```html
<!-- Navigation section -->
<nav>
  <!-- Navigation content -->
</nav>
```

#### Avoid Over-Commenting
Don't comment on obvious code. Use comments only where necessary to explain complex or non-obvious sections.

**Bad:**
```html
<h1>Welcome</h1> <!-- This is a heading -->
```

**Good:**
```html
<!-- Main page header -->
<h1>Welcome</h1>
```

#### Comment Closing Tags in Complex Structures
For deeply nested elements, add comments to closing tags to improve readability.

```html
<div class="container">
  <section class="content">
    <article>
      <!-- Article content -->
    </article>
  </section> <!-- End of content section -->
</div> <!-- End of container -->
```

#### Use Consistent Comment Style
Maintain a uniform commenting style throughout your document.

```html
<!-- Header Section -->
<!-- Main Content -->
<!-- Footer Section -->
```

#### Never Include Sensitive Information
Never put passwords, API keys, or sensitive data in comments. Although comments don't display in the browser, they are visible in the source code.

**Never do this:**
```html
<!-- API Key: 12345-secret-key-67890 -->
```

---

## 2. Indentation

### General Rules
- **Use spaces, not tabs**: Different editors interpret tabs differently. Use spaces for consistency.
- **2-space indentation**: Use two spaces per indentation level (alternatively, 4 spaces is also acceptable if consistently applied).
- **Indent nested elements**: Each nested child element should be indented exactly once inside its parent.

### Indentation Examples

**Bad indentation:**
```html
<div>
<p>Paragraph</p>
<ul>
<li>Item 1</li>
<li>Item 2</li>
</ul>
</div>
```

**Good indentation:**
```html
<div>
  <p>Paragraph</p>
  <ul>
    <li>Item 1</li>
    <li>Item 2</li>
  </ul>
</div>
```

### Block Elements
- Place a line break after every block element
- Do not place multiple block elements on the same line

**Bad:**
```html
<p>First paragraph</p><p>Second paragraph</p>
```

**Good:**
```html
<p>First paragraph</p>
<p>Second paragraph</p>
```

### Nesting Rules
- Close tags in the opposite order they were opened
- Always nest inline elements inside block elements

**Bad:**
```html
<body>
  <a href="#">Link</a>
</body>
```

**Good:**
```html
<body>
  <p>
    <a href="#">Link</a>
  </p>
</body>
```

---

## 3. Readability

### Use Semantic HTML5 Elements
Always use semantic tags to make your code more readable and accessible.

```html
<header>
  <nav>
    <!-- Navigation links -->
  </nav>
</header>

<main>
  <article>
    <section>
      <!-- Content -->
    </section>
  </article>
</main>

<footer>
  <!-- Footer content -->
</footer>
```

### Naming Conventions
- Use lowercase for all element names and attributes
- Use meaningful, descriptive names for classes and IDs
- Use kebab-case for multi-word class names

```html
<div class="user-profile">
  <img src="avatar.jpg" alt="User avatar" class="profile-image">
</div>
```

### Line Length
- Keep lines under 80 characters when possible
- Break long attribute lists across multiple lines

```html
<img 
  src="image.jpg" 
  alt="Description of image" 
  class="responsive-image"
  loading="lazy">
```

### Attribute Order
Maintain consistent attribute order for readability:
1. Class
2. ID
3. Data attributes
4. Source/href
5. Other attributes

```html
<a class="button" id="submit-btn" data-action="submit" href="/submit">Submit</a>
```

### Avoid Trailing Whitespace
Do not leave trailing spaces at the end of lines.

### Blank Lines for Separation
Use blank lines to separate large or logical code blocks for better readability.

```html
<header>
  <!-- Header content -->
</header>

<main>
  <!-- Main content -->
</main>

<footer>
  <!-- Footer content -->
</footer>
```

---

## 4. Security

### HTML Injection Prevention

#### Validate and Sanitize User Input
Always validate and sanitize any user-provided data before rendering it in HTML.

- Use HTML sanitization libraries to replace dangerous HTML tags with safe alternatives or HTML entities
- Never trust user input directly in your HTML

#### Avoid Inline JavaScript
Do not use inline event handlers as they can be vectors for XSS attacks.

**Bad:**
```html
<button onclick="handleClick()">Click me</button>
```

**Good:**
```html
<button id="submit-button">Click me</button>
<!-- Handle events in separate JavaScript file -->
```

### Cross-Site Scripting (XSS) Prevention

#### Escape User-Generated Content
Always escape special characters in user-generated content:
- `<` becomes `&lt;`
- `>` becomes `&gt;`
- `"` becomes `&quot;`
- `'` becomes `&#x27;`
- `&` becomes `&amp;`

#### Use Content Security Policy (CSP)
Implement CSP headers to restrict sources of executable scripts.

```html
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; script-src 'self' https://trusted-cdn.com">
```

### Form Security

#### Avoid Dangerous Attributes
Be cautious with form attributes that can be exploited:
- Avoid user-controlled `formaction` attributes
- Sanitize or avoid user-controlled `form` attributes
- Be careful with `id` attributes on forms

**Example:**
```html
<!-- Potentially dangerous if action is user-controlled -->
<form action="/submit" method="POST">
  <input type="text" name="username" required>
  <button type="submit">Submit</button>
</form>
```

#### Use HTTPS
Always submit forms over HTTPS to protect data in transit.

### Clickjacking Prevention

#### Use X-Frame-Options
Prevent your site from being embedded in iframes on malicious sites.

```html
<meta http-equiv="X-Frame-Options" content="DENY">
```

#### Implement Sandbox Attributes
When embedding iframes, use restrictive sandbox attributes.

```html
<iframe src="content.html" sandbox="allow-scripts allow-same-origin"></iframe>
```

### Web Storage Security

#### Don't Store Sensitive Data
Never store passwords, tokens, or sensitive information in localStorage or sessionStorage without encryption.

#### Validate and Sanitize Data
Always validate data retrieved from web storage before using it.

### CORS (Cross-Origin Resource Sharing)

#### Be Restrictive with CORS
Ensure URLs responding with `Access-Control-Allow-Origin: *` do not contain sensitive information.

### Additional Security Measures

#### Keep Dependencies Updated
Regularly update all libraries, frameworks, and dependencies to patch security vulnerabilities.

#### Use Subresource Integrity (SRI)
When loading resources from CDNs, use SRI to ensure files haven't been tampered with.

```html
<script 
  src="https://cdn.example.com/library.js" 
  integrity="sha384-oqVuAfXRKap7fdgcCY5uykM6+R9GqQ8K/ux..."
  crossorigin="anonymous">
</script>
```

#### Implement Proper Authentication
Never rely solely on client-side validation or authentication. Always validate on the server side.

---

## 5. Additional Best Practices

### Use DOCTYPE Declaration
Always include the HTML5 DOCTYPE at the beginning of your document.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document Title</title>
  </head>
  <body>
    <!-- Content -->
  </body>
</html>
```

### Specify Language and Character Encoding
Always specify the document language and character encoding.

```html
<html lang="en">
  <head>
    <meta charset="UTF-8">
  </head>
</html>
```

### Include Viewport Meta Tag
For responsive design, always include the viewport meta tag.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### Use Alt Attributes for Images
Always provide descriptive alt text for images for accessibility.

```html
<img src="logo.png" alt="Company logo">
```

### Close All Tags
Although HTML5 allows some tags to be unclosed, always close all tags for consistency and compatibility.

### Validate Your HTML
Regularly validate your HTML using tools like the W3C Markup Validation Service.

---

## Summary

Following these best practices will result in:
- **Maintainable code**: Easy for you and others to understand and modify
- **Secure applications**: Protected against common web vulnerabilities
- **Accessible content**: Usable by all users, including those with disabilities
- **Better performance**: Optimized and efficient HTML structure
- **Professional quality**: Code that meets industry standards

Remember: Clean, well-documented, and secure HTML is the foundation of quality web development.

---

## References

- W3C HTML5 Specification
- OWASP HTML5 Security Cheat Sheet
- MDN Web Docs HTML Guide
- Google HTML/CSS Style Guide