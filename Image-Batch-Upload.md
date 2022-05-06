# Image Batch Upload

## TLDR

- Image Batch Upload by Yourself
  - If you want to use the old `Images URL Generator`, here is the reason we don't support them
  - The `Images URL Generator` is developed by the BE team so we don't have access to maintain it. If you want to use it still but it doesn't work, you need to contact the owner from BE by yourself to fix it.

- Image Batch Upload by Client
  - If your client want to develop by themselves and ask for a training session
  - Create a task and put it under `Help and Training`
  - We will teach the client to use a open source project
    - https://github.com/tfrancoi/odoo_csv_import

- Image Batch Upload by Tech Team
  - If you want to ask for tech team to help batch uploading image. 
  - Create a task and put it under `Help and Training`
  - And follow the below procedure to setup the folder for image upload

## Image Batch Upload by Tech Team 

- Reference: [Link](https://docs.google.com/document/d/1xlR9_fswbW1eUIEl1Z9zRNbKFbUZX8YznjLwHBGmNlc/edit?usp=sharing)

Currently, we provide two options for setting up the image upload data.

- Google Drive
- Url

### Option 1: Google Drive

Scenario: Import image to product (Reference: product.template.csv)
1. Export xmlid from the system with the product you want to import the image
2. Create a spreadsheet with column id, image_1920 (Include extra if you want to add extra image)
   - id: the xmlid of the record
   - image_1920: folder name + image file name
     - For example, you have an image image.png and put it under main folder, the image_1920 data will be main/image.png
   - Do not include other fields column as the system will update the column data as well
3. Prepare the image in the corresponding folder
4. Grant us permission to access to the folder

P.S. If you want to import image to product.product, you should use product.product xmlid and the file name should be product.product.csv

### Option 2): Url

Sometimes we don't want to download all the images and the clients happened to provide the list of the image url

Scenario: Create attachment under corresponding resources models (Reference: ir.attachment.csv)
1. Prepare the image url list
2. Create a csv with column name, res_model, res_id, datas
   - name: whatever name is okay, or can ask the tech to scrap the name from the file
   - res_model: model to attached to, can refer to ir.attachment.csv for the format
   - res_id: id of the record to attached to
   - datas: url of the image
3. Send us the csv so we could proceed

### Additional for Odoo.sh

1. We also require the API key in order to update the image to production and staging. You could refer to the image below on how to create an API key and ask the client to create one.
2. Send the API key to TC in private chat (Discord message, etc.)
3. Remove the API key once the upload is done.

![pasted image 0](https://user-images.githubusercontent.com/85471608/166912347-7978ea03-b067-4f47-9b9e-992a90f94910.png)

