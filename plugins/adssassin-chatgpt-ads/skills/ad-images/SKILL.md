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
   - Design it in two columns. The square SVG (1080 x 1080) is the visual: the product
     photo or screenshot as the hero, the logo small in a corner, the brand colours.
     The text panel, `side_svg` (840 x 1080), has the logo at the top and the big
     headline on the brand's background. Call `render_ad_graphic` with both: landscape
     placements show the text on the left and the square on the right, and square
     placements show the square. Pass its `image_crop` on to `show_ad_preview` and
     `build_chatgpt_campaign`.
   - The logo is the brand's real logo file (`brand.logo_url` from the profile, placed
     with `<image href>`). Never type the brand name as a stand-in. If there's no logo
     file or it won't load, find it on the site or ask the user.
   - Use a site photo as is, without a design, only when the user asks for it. An
     image the user attached goes in with `upload_ad_image`.
3. Check the previews each tool returns: text large enough to read on a small card, the
   logo on a contrasting area, nothing important near the edges.
4. Use the returned `image_url` in the ad, and `show_ad_preview` to show both placements
   before anything is created.

Only the advertiser's own images, or images made for them, go in their ads.
