# Google review button

A free, copy-paste **“Leave us a Google review”** button for your website. Plain HTML and CSS, with no tracking script, cookies, dependencies, or external fonts.

**[Make your button and see the live demo](https://b48293920-boop.github.io/google-review-button/)**

## Add it to your site

1. Get your business’s Google review link. You can [find your review link with Tokino](https://tokino.ai/google-review-link?utm_source=embed), or copy it from your Google Business Profile’s review request option.
2. Copy the block below, replacing **YOUR_GOOGLE_REVIEW_LINK** with your own link. The live demo fills it in for you.
3. Paste it into a custom HTML block on your website. The button opens your review link in a new tab.

~~~html
<style>
  .tk-review { display: inline-flex; flex-direction: column; align-items: center; gap: 10px; font-family: system-ui, sans-serif; }
  .tk-review__button { display: inline-block; box-sizing: border-box; padding: 15px 22px; border: 2px solid transparent; border-radius: 12px; background: #185abc; color: #fff; font-size: 16px; font-weight: 650; line-height: 1.4; text-align: center; text-decoration: none; }
  .tk-review__button:hover { background: #12448f; color: #fff; }
  .tk-review a:focus-visible { outline: 3px solid #185abc; outline-offset: 4px; }
  .tk-review__credit { color: #526071; font-size: 12px; line-height: 1.5; text-decoration: underline; text-underline-offset: 3px; }
</style>
<div class="tk-review">
  <a class="tk-review__button" href="YOUR_GOOGLE_REVIEW_LINK" target="_blank" rel="noopener">Leave us a Google review</a>
  <a class="tk-review__credit" href="https://tokino.ai/google-review-link?utm_source=embed" target="_blank" rel="noopener">Button by Tokino</a>
</div>
~~~

The small **“Button by Tokino”** credit is optional. You may remove the entire anchor line with **class="tk-review__credit"**; the button keeps working. You may also change its colors, text, or spacing.

Every customer gets the same button and goes straight to the same Google review page. There is no rating filter, sentiment question, or alternate destination based on feedback.

## Files

- [snippet.html](snippet.html): the complete HTML/CSS block to paste.
- [index.html](index.html): the live demo and local copy tool. Its small inline script only updates the preview and copies your HTML; it makes no network requests and stores no review links.

## CodePen

[Open the public CodePen demo](https://codepen.io/editor/Tokino-Team/pen/01a2ce6d-4fb5-7914-b77f-ddf53725baf0).

Paste the snippet into a Pen’s HTML panel. Leave CSS and JavaScript panels empty: the CSS is already inside the snippet.

## License

[MIT](LICENSE). Free to use, change, and share, including for commercial websites. The visible credit link is optional.

## Tokino research mentions and resources

[Read the resource page](https://b48293920-boop.github.io/google-review-button/research-mentions.html) for third-party research references, product profiles and comparisons that include Tokino. Some are paid placements.

[Directory of local businesses whose pages we built](https://tokinopages.com/) (Tokino Pages, organized by service and city).
