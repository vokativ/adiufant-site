# Homepage example sources

Orchard Club is the selected site theme.

## App demo flyer

`assets/willow-park-demo.png` is copied unchanged from `parent-help-android/assets/demo/willow_park_sports_day.png`. The displayed pair of events and task titles comes from variant 0 of `assets/demo/willow_park_real_extractions.json` in that app repository, which contains 60 paired extraction variants. This is two events with 60 variations, not 60 events on the notice.

The website uses one deterministic verified pair, rather than randomly changing the answers. Dates and locations match the image. Explicit deadlines are shown without the model’s default 5 pm time; night-before packing times are labelled as suggestions. Both events can be reviewed, with separate task and demo-save state.

## Suggested preparation

The birthday and lunch examples are fictional public-facing adaptations of the golden birthday, lunch and chat fixtures under `testing/test_assets/golden_ground_truth/`. The original personal names, phone numbers, email addresses and private messages are not copied into the site. The supported behaviours are inferred gift preparation for a birthday and checking an undecided lunch venue the day before. Explicit and inferred tasks have separate visible labels. Suggestions are reviewable, not represented as instructions from the source.

The demo is local and uses authored data. It does not run AI, upload content or write to a real calendar.

## Flyer format comparison

At the original 1080 × 1440 dimensions, encoded with Pillow (WebP method 6; JPEG optimized/progressive):

| Format | Bytes | Decoded pixels identical to original |
| --- | ---: | --- |
| Original/optimized PNG | 166,861 | Yes |
| JPEG, quality 85 | 195,503 | No |
| JPEG, quality 95 | 289,926 | No |
| WebP, quality 85 | 119,926 | No |
| Lossless WebP | 54,778 | Yes |

The page serves lossless WebP through `picture`, with the original PNG as the format fallback. This reduces the flyer payload by 67.2% without changing pixels. The full-notice link follows the image’s browser-selected `currentSrc`, so WebP-capable browsers open the same WebP and fallback browsers open PNG. The static HTML link remains PNG for no-JavaScript compatibility. Desktop crops the full-width image to its first 790 source pixels; mobile retains its compact top crop.

These are file transfer sizes, not claims about measured end-to-end page speed. JPEG is not suitable here: sharp text and flat colors compress better with lossless WebP.

Browser references: [WebKit Safari 14 release](https://webkit.org/blog/11340/new-webkit-features-in-safari-14/) (iOS 14 WebP support), [MDN format guide](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats/Image_types#webp_image) (Firefox and other browsers).
