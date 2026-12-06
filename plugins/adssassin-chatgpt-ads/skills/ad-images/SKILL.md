---
name: ad-images
description: Design on-brand images for ChatGPT ads, graphics built around the business's own photos, square first with a landscape version built around them. Use whenever a campaign or ad needs images, when someone needs an ad image, wants to use photos from their site, attaches an image for an ad, or asks for a graphic with their logo and colours.
---

# Images for ChatGPT ads

A single-image chat card shows in square (1:1) and landscape (16:9) placements from one
file. The square is designed first; the tools build the landscape version around it.

1. `get_business_profile` for the brand guide (colours, fonts, logo, visual style) and
   `get_chatgpt_ads_playbook` with topic `images`.
2. Design the image. Do this by default, without waiting to be asked:
   - Look at the business's own images first: `inspect_ad_images` on the image
     candidates from the profile or the site, to see what each shows.
   - Design a square SVG (1080 x 1080) around the best of them: the product photo or
     screenshot as the hero, the logo, the brand colours and fonts, and a large
     headline. Call `render_ad_graphic`. It renders the square and builds the 16:9
     around it; choose the side fill with `wings` (blur, a brand colour) or `wings_svg`.
   - Use a site photo as is, without a design, only when the user asks for it. An
     image the user attached goes in with `upload_ad_image`.
3. Check the previews each tool returns: text large enough to read on a small card, the
   logo on a contrasting area, nothing important near the edges.
4. Use the returned `image_url` in the ad, and `show_ad_preview` to show both placements
   before anything is created.

Only the advertiser's own images, or images made for them, go in their ads.
