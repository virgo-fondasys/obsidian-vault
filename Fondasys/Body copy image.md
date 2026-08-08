We have three solutions
1. We update the extension, we add new logic after we upload the image we will do fetch loop to the directus to get the bsx image data. we need to do that because the flow running  asynchronus so when we upload the image we don't get the bsx image data, we must wait the flow finish to run. after 5 loop if the bsx image still not updated we return the directus files data.
2. change the directus flow to synchronus operation so when we can get the image after the bsx image is updated.
3. In the https://australia-southeast1-persuasive-zoo-684.cloudfunctions.net/bsx-pubsub-middleware/publish app, change the logic. don't create new file name but use the directus file name
![[Pasted image 20251124101314.png]]
in the original_image_jpg change from image/2024/11/21/image-6135e192f4.jpg to images/{{directus file rid}}