This is a guide on how to get the textual information from an Instagram data export, for personal use/using with GCSearch.

1. Open [Instagram](https://www.instagram.com) on desktop. In the bottom left, click *More*->*Settings*.

![More -  Settings](https://github.com/user-attachments/assets/00ba9295-e988-4971-beac-a75a67a7f23c)

2. Click on the *See more in **Accounts Centre*** button. 

![accounts center](https://github.com/user-attachments/assets/fa86465d-084c-443b-a9d5-1a931f11eb82)

3. Click on the *Your information and permissions* on the left hand side menu. 

![your info](https://github.com/user-attachments/assets/34d97569-4153-4096-9ecb-a6e87c4c7445)


4. Click on the *Download your information* button. 

![download your information](https://github.com/user-attachments/assets/ca3ad107-0546-45db-9c82-b99eac6d30e1)

5. In the pop-up, click on *Download or transfer information*. 

![Pasted image 20250208185906](https://github.com/user-attachments/assets/5ddae8b0-536d-42bc-89c9-c21a3c19fd7e)

6. Here you'll be given the option to download all available information. While you would think downloading selective information would be more efficient memory-wise, Instagram will always download a copy of all the images whenever you download your messages, which make up the majority of the file size. GCSearch will parse whatever folder this data is downloaded into as long as images are selected, whether that be a full download or partial. In my personal testing, my "full" information was around 47GB, and my "partial" message data was still around 39GB. Users who desire solely text must unfortunately download many images before the text file is discovered.

![Pasted image 20250208191326](https://github.com/user-attachments/assets/a3c9e85a-f6d1-447e-91a4-2f9ff0f2c9a7)


7. We're going to download some of our information for this tutorial, but rest assured *GCSearch* works for All information exports, as the structure remains the same. Click on one of these buttons to customise the file export.

8. *GCSearch only works for `JSON` exports*. We reccomend keeping *Media Quality* low, and setting the date range to *All time*.

![Pasted image 20250208191654](https://github.com/user-attachments/assets/32507735-b480-4138-9852-73ff77d6fcf8)

9. Once you click *Create files* at the bottom, this sends a request to Instagram for them to get it ready. They will send you an email once this is prepared. Navigate back to the same page, and once at the part from step 5, you will see your download available. 

![Pasted image 20250208192452](https://github.com/user-attachments/assets/dcf80a13-f997-4bbf-8330-e0147b5e8f5a)



10. This is the most tedious step. Instagram will present multiple unlabeled folders here, and the chat information is present in *one* of them. These files must be downloaded one-by-one. Instagram provides no indication of which files have already been downloaded, and randomly names them too. GCSearch provides tools to scan through several zip files and find the desired one for you, but you must make a choice - do you manually check for the correct zip file, or download all of them? *Downloading all the zip files is a requirement if you want your images saved locally*. 

![Pasted image 20250208192732](https://github.com/user-attachments/assets/7d46551b-ab50-4dac-98d5-c48b9893893f)

11. **GCSearch needs these archives as input to allow you to search your chats. If you are following this guide for use with GCSearch, stop here, and upload the compressed zip archives - any amount, as long as it contains the "correct one". If you want the raw data, follow the remaining optional steps.**
12. Most of the zip archives contain the root directory `your_instagram_activity/messages/inbox`, with a subdirectory for each folder. Do not be fooled - these only contain some media for the specified chat. 

![Pasted image 20250208194224](https://github.com/user-attachments/assets/ccfea04f-c635-4cac-ad58-b3478e91e591)

13. The zip file with the correct structure will have multiple root-level directories. Messages are located within `your_instagram_activity/messages/inbox`, and inside each of the folders for each chat there will be several `message_{X}.json` files. These contain the textual information for the chats.

![Screenshot_20250208_200109](https://github.com/user-attachments/assets/ce6d1c82-9d71-46a7-8f87-46be3f39d13c)



