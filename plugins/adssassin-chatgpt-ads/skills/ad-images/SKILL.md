---
name: ad-images
description: Make on-brand images for ChatGPT ads, designed square first with a landscape version built around them, from the business's own photos or a designed graphic. Use when someone needs an ad image, wants to use photos from their site, attaches an image for an ad, or asks for a graphic with their logo and colours.
---

# Images for ChatGPT ads

A single-image chat card shows in square (1:1) and landscape (16:9) placements from one
file. The square is designed first; the tools build the landscape version around it.

1. `get_business_profile` for the brand guide (colours, fonts, logo, visual style) and
   `get_chatgpt_ads_playbook` with topic `images`.
2. Pick the source, in this order:
   - The business's own images: `inspect_ad_images` on the image candidates from the
     profile or the site, to see what each shows and whether it fits.
   - A designed graphic (logo, brand colours, a large headline, a product shot):
     design a square SVG (1080 x 1080) and call `render_ad_graphic`. It renders the
     square and builds the 16:9 around it; choose the side fill with `wings` (blur, a
     brand colour) or `wings_svg`.
   - An image the user attached: `upload_ad_image`.
3. Check the previews each tool returns: text large enough to read on a small card, the
   logo on a contrasting area, nothing important near the edges.
4. Use the returned `image_url` in the ad, and `show_ad_preview` to show both placements
   before anything is created.

Only the advertiser's own images, or images made for them, go in their ads.
