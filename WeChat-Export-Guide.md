# 📖 数据解析教程（GitHub Wiki）
[中文教程](#中文教程) 

[English Guide](#english-guide)

## 中文教程
## 1.下载并安装[Memotrace](https://memotrace.cn/)

## 2.登录微信
请确保微信已登录

**操作步骤：**
- **安卓**：`微信 > 我 > 设置 > 聊天 > 迁移聊天记录`
- **iOS**：`微信 > 我 > 设置 > 通用 > 聊天记录迁移`

> **提示：** 请 **重启微信** 以确保数据已同步。

---

## 3.点击获取信息
1. 进入 MemoTrace，点击 **"获取信息"**。

![image](https://github.com/user-attachments/assets/07658536-c589-4c88-89e6-094ad75af33f)

2. 若失败，尝试：
   - 重新启动微信并重试。
   - 确保微信数据库路径正确。

---

## 4.设置微信路径
1. 进入微信 `设置 > 文件管理`。

![image](https://github.com/user-attachments/assets/d71414b2-877a-418a-8936-bcad802d0f15)

2. 选择 `wxid_xxx` 文件夹，并确保与 MemoTrace 读取的 `wxid` 一致。

![image](https://github.com/user-attachments/assets/0e201481-2e1d-48d9-845e-83e36f1005f9)


---

## 5.解析数据 / 增量解析
- **解析数据**：留痕没有该微信账号数据（第一次解析、删除过账号或者手动删除过数据库），选择解析数据，成功之后会有弹窗提醒，点击“OK”即可
- **增量解析**：留痕已经有该微信账号数据，且在留痕已登录该账号，选择增量解析，将微信更新数据同步更新至留痕，成功之后会有弹窗提醒，点击“OK”即可。

![image](https://github.com/user-attachments/assets/1eb5c3dc-feee-4349-a3f3-ccda6e14f96d)


---
## 6.导出聊天记录
好友->导出聊天记录->选择想要的格式->选择导出的消息类型->开始导出，导出为CSV格式，选择文本，图片，视频等想要解析的内容

![image](https://github.com/user-attachments/assets/9921b740-a19d-49a8-bc61-4ea5aaa93b46)

导出后会有消息提示

![image](https://github.com/user-attachments/assets/34e1e7d5-8467-4236-905a-1548442c40eb)

导出文件在所选路径下

![image](https://github.com/user-attachments/assets/ba4d5dd7-dec6-403d-9269-32c6cf7ca3ec)


[中文教程](#中文教程) | [English Guide](#english-guide)

---

## **English Guide**

## 1. Download and Install [MemoTrace](https://memotrace.cn/)
Make sure you have installed **MemoTrace** before proceeding.

---

## 2. Log in to WeChat
Ensure that you are logged into WeChat before starting.

### **Steps:**
- **Android:** `WeChat > Me > Settings > Chats History Migration & Backup> Migration
- **iOS:** `WeChat > Me > Settings > > Chats History Migration & Backup> Migration

> **💡 Note:** **Restart WeChat** to ensure the latest data is synchronized.

---

## 3. Click "Get Information"
1. Open **MemoTrace** and click **"Get Information"**.

![be62480d26aa60295a49438580f7508](https://github.com/user-attachments/assets/d7d17a57-c1b5-4f0a-9d88-1f88e811bd88)
2. If retrieval fails, try:
   - Restarting WeChat and retrying.
   - Ensuring the WeChat database path is correct.

---

## 4. Set the WeChat Path
1. Navigate to `WeChat > Settings > File Management`.

![f9087f3185be6d2890a459cdbae6af3](https://github.com/user-attachments/assets/c73fee84-f699-4330-a8fd-f1b8704083f4)

2. Select the `wxid_xxx` folder and ensure it matches the `wxid` displayed in **MemoTrace**.

![f0f9794daa349d5d3066b08b38e5ccd](https://github.com/user-attachments/assets/86d34ef4-f9f2-4f82-b496-a5d20a734cef)
---

## 5. Parse Data / Incremental Parsing
- **Parse Data:** If **MemoTrace** does not have data for this WeChat account (e.g., first-time parsing, deleted account, or manually deleted database), select **Parse Data**. A confirmation popup will appear after success; click **"OK"**.
- **Incremental Parsing:** If **MemoTrace** already has data for this WeChat account and you are logged in to the same account, select **Incremental Parsing** to update the database with the latest messages. A confirmation popup will appear after success; click **"OK"**.

![914519708b63faaf94fdf38fc33f78c](https://github.com/user-attachments/assets/2fae29e6-697e-4766-8f97-50ae300b62e0)
---

## 6. Export Chat History
1. Navigate to **Friends > Export Chat History**.
2. Select the **desired export format**.
3. Choose the **type of messages** to export.
4. Click **Start Export**.
5. The exported file will be in **CSV format**, including texts, images, videos, or other selected content.

![9eb625239bbb5839506e64bfed93dc6](https://github.com/user-attachments/assets/6b4c477e-5078-4bf3-a01a-7fdffc274156)

6. A message will confirm the export success.

![d9f8eb786d9b4fc6e02beee8d3b31f3](https://github.com/user-attachments/assets/baadbf0f-7309-404a-bebd-c58ff882f33d)

7. The exported file will be stored in the selected path.

![7f26fe29d66b4a9d82435c3c5fcb69e](https://github.com/user-attachments/assets/79d76a0e-240a-4fa4-8ce1-826409f1ed14)
---



