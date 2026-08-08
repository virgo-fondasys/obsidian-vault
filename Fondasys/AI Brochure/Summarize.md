# System Design
## Full AI
Read PDF -> Generate Prompt for image generation -> AI Generate Image -> Upscale the image with Upscaler AI -> Done

With this we can use AI to read the pdf then with that data, we can ask AI to generate a good prompt to generate image then we can use it to generate image, but because image from AI is not print-safe so we need to upscale it
### Cons If we full use AI to generate brochure
1. Consistency issue like layouts, margin, spacing, and others
2. Not "print-safe" sometimes some designs might look great on a screen but appear blurry, distorted, or pixelated when printed. AI usually use generate image with 72 DPI, but we need 300 DPI for print. we need to upscale the image.
3. Lack of Print-Friendly File Types
4. Copyright  Issues
5. Text rendering is unreliable (misspellings, weird fonts), 
6. output is raster (not vector, so not truly print-safe at large sizes), 
7. The output is not editable without redesigning from scratch


## AI + Figma REST API (Cancel)
Read PDF -> Generate structured Data -> Generate prompt for image to use template from Figma and fill content in the figma -> Designer edit and finishing -> Done

We can try to make a brochure use Figma, so we gonna read a PDF to get product data, then we will use AI to make a body request in JSON then we use that JSON to send api to the FIGMA, with this we can edit the brochure, we can export to a better version.

reason to cancel ; **FIGMA REST API ONLY GIVE "GET" ENDPOINT.**


## Figma Plugin API + AI  + Backend Services
We will create a figma plugin that will call our backend API and backend api will process the request, then we create the design in the figma plugin.

Figma plugin job:
get the pdf from user, 
upload the pdf to backend
rendering the UI based on the data from backend

Backend Job:
Get and process the pdf from plugin
Communicating with AI
Create a structured data

Note: it's not recommended to put all the logic in the plugin, because of the security & scalability. the figma plugin job is on point only send request and rendering UI.

### Cons if we use Figma Plugin Api + AI + Backend services
1. Rendering engine lives inside Figma. means someone must open figma and run the plugin when do design
2. Two codebases means maintenance will be a bit challenging
3. tightly coupled to Figma, if figma depedency change means we need to check and change our code too.
4. Need more development time
5. need to learn Figma Plugin API

# Claude + Canva API
We will use claude to make a design in the canva, so we need to connect our claude to canva.
then we can edit and export to print-safe format.
# AI + PPT
