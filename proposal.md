# Dot Bookstore: Website Overhaul Proposal

Author: Abdulrahman Fadl · Group 3 · 1 January 2027

## 1. Today’s site: what it has, and 3 problems

The old site is a set of hand-edited pages. The book list is out of date, and customers cannot order or ask to be notified. A Mobile Lighthouse run on it shows three main problems:

- **Slow loading:** Performance 38, Largest Contentful Paint (LCP) 7.8 s, with a 2.4 MB hero photo.
- **Hard to read and use:** Accessibility 72, with light grey text and book covers without alt text.
- **Not secure:** Best Practices 75, with pages loaded over `http://`.

## 2. Lighthouse audit

This audit is of our current lab page, on Mobile.

![Lighthouse scores](images/lighthouse-before.png)

| Category | Score | Top finding (element or file) | Fix |
|---|---|---|---|
| Performance | 100 | Render-blocking request: `style.css` | Keep the CSS small; inline critical styles if it grows |
| Accessibility | 100 | No failed checks shown by the score | Keep contrast and semantic HTML as content grows |
| Best Practices | 96 | Console error: `favicon.ico` returns 404 | Add a favicon and link it in `<head>` of `index.html` |
| SEO | 90 | No meta description (`<head>` in `index.html`) | Add `<meta name="description">` with a short store summary |

## 3. Goals

1. Lighthouse Mobile Performance of at least 90, with LCP of 2.5 s or less.
2. Accessibility and SEO of at least 95, with alt text on every book cover.
3. A customer can search the catalogue and send a “Notify me” request, with all of 20 valid test requests saved in the database.

## 4. Proposed site

| Page or feature | Type | Why |
|---|---|---|
| About | Static | Content rarely changes. |
| Catalogue with search | Full-stack | Book data and availability change often. |
| Notify me form | Full-stack | Requests must be validated and stored. |

## 5. Tools

- **Front end:** HTML, CSS and JavaScript, hosted on GitHub Pages.
- **API:** Java with Spring Boot, on a separate host because GitHub Pages serves only static files.
- **Database:** PostgreSQL.
- **Collaboration and quality:** Git, GitHub and Lighthouse.

## 6. Plan

1. **Phase 1:** a fast, accessible static site over HTTPS, with Home and About pages.
2. **Phase 2:** the database, API and searchable catalogue.
3. **Phase 3:** the “Notify me” form, connected to catalogue books.

## 7. How we work

Each task gets its own short-lived branch from an up-to-date `main`. The developer opens a pull request, and at least one teammate reviews it. The author fixes the comments on the same branch. The author merges after approval, and nobody pushes directly to `main`.

## 8. Risks

| Risk | What we would do |
|---|---|
| The catalogue data is wrong or out of date. | Clean it before import and give the owner responsibility for updates. |
| The form collects spam or exposes email addresses. | Validate input, limit request rates, use HTTPS and restrict database access. |

## Part A answers

**1. Static or full-stack?** A static site sends ready-made files, while a full-stack app uses a front end, an API and a database to handle changing data. The About page should be static because its content rarely changes. The catalogue should be full-stack so stock and book details can be updated and searched from one source. The “Notify me” form also needs a back end to validate and store each request, which GitHub Pages cannot do by itself.

**2. Three most important problems.** The 7.8 s LCP hurts phone users, especially on slow connections, so we would resize and compress the 2.4 MB hero photo and serve responsive images. Light grey text and missing alt text hurt people with low vision or screen readers, so we would increase contrast and describe each cover. Loading over `http://` puts visitors’ privacy and page integrity at risk, so we would enable HTTPS and redirect all HTTP traffic. The missing meta description matters too, but it is less urgent than these three.

**3. Build order.** We would first build the fast, accessible static pages, because they fix current problems and give customers something usable early. Second, we would build the database, API and catalogue search, since the form depends on book records. Third, we would add the “Notify me” form and connect each request to a book. Developers would work on separate branches and merge reviewed pull requests, updating their branches from `main` and resolving conflicts so that nobody’s work is overwritten.
