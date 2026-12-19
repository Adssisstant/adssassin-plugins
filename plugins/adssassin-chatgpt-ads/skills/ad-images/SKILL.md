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
   - Design the square SVG (1080 x 1080) first, as the full ad in one centred column:
     the logo, a large headline and the visual (the product photo or screenshot as
     the hero), in the brand colours and fonts. Square placements show exactly this.
   - Then design the 16:9 sides: `wings_svg` (1920 x 1080, its middle 1080 covered by
     the square) continues the square's design outwards, with the same background,
     gradient or pattern, shapes and accents, or product imagery lining up with the
     square's edges. Call `render_ad_graphic` with both. A plain fill (`wings` blur or
     a colour) only when the user asks for it.
   - The logo is the brand's real logo file (`brand.logo_url` from the profile, placed
     as an image element in the SVG). Never type the brand name as a stand-in. If there's no logo
     file or it won't load, look on the site; if you still can't get it, stop and ask
     the user for their logo file before designing, and save it in the brand
     guide (`save_business_profile`, `brand.logo_url`).
   - Use a site photo as is, without a design, only when the user asks for it. An
     image the user attached goes in with `upload_ad_image`.
3. Check the previews each tool returns: text large enough to read on a small card, the
   logo on a contrasting area, nothing important near the edges.
4. Use the returned `image_url` in the ad, and `show_ad_preview` to show both placements
   before anything is created.

Only the advertiser's own images, or images made for them, go in their ads.
