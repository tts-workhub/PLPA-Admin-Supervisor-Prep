# **PLPA Admin Supervisor (BPS-14) Preparation Portal & Backend Deployment Guide**

This repository contains the complete interactive preparation portal and backend database connectors for **Hafiz Zaheer Ahmad's** candidate preparation for the **Pakistan Land Port Authority (PLPA)** recruitment exam (BPS-14 Admin Supervisor \- Islamabad HQ, July 2026).

## **🚀 Quick Setup Instructions**

### **1\. Front-End Hosting options**

#### **Option A: Google Sites (Easiest)**

1. Go to [Google Sites](https://sites.google.com) and create a new blank site.  
2. In the right panel, click **Insert** ![][image1] **Embed** (\< / \> Embed Code).  
3. Copy the entire content of plpa\_prep\_portal.html and paste it into the code box.  
4. Expand the embedded box to fill the entire screen width and height.  
5. Click **Publish**. Your interactive portal is now live and accessible on any device\!

#### **Option B: GitHub Pages / Vercel / Netlify**

1. Upload plpa\_prep\_portal.html to a GitHub repository as index.html.  
2. Turn on **GitHub Pages** under Repository Settings ![][image1] Pages.  
3. Access your live portal link directly from your browser or mobile phone\!

## **📊 Google Sheets & Apps Script Backend Setup (Code.gs)**

Follow these steps to log all test scores, mock exam results, and typing WPM performance automatically to a Google Sheet:

1. Open [Google Sheets](https://sheets.google.com) and create a new blank spreadsheet named PLPA\_Candidate\_Database.  
2. Click **Extensions** ![][image1] **Apps Script**.  
3. Replace any default code in Code.gs with the following script:

function doPost(e) {  
  try {  
    var data \= JSON.parse(e.postData.contents);  
    var sheet \= SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();  
      
    // Auto-create headers if sheet is empty  
    if (sheet.getLastRow() \=== 0\) {  
      sheet.appendRow(\["Timestamp", "Candidate Name", "Test Type", "Score/WPM", "Accuracy", "Details"\]);  
    }  
      
    sheet.appendRow(\[  
      new Date(),  
      data.candidateName || "Hafiz Zaheer Ahmad",  
      data.testType,  
      data.score,  
      data.accuracy,  
      data.details || ""  
    \]);  
      
    return ContentService.createTextOutput(JSON.stringify({result: "success"}))  
      .setMimeType(ContentService.MimeType.JSON);  
  } catch (err) {  
    return ContentService.createTextOutput(JSON.stringify({result: "error", message: err.toString()}))  
      .setMimeType(ContentService.MimeType.JSON);  
  }  
}

4. Click **Deploy** (top right) ![][image1] **New deployment**.  
5. Select **Type:** Web App.  
   * **Description:** PLPA Portal Backend API  
   * **Execute as:** Me (your email)  
   * **Who has access:** Anyone *(Crucial for web app sync)*  
6. Click **Deploy** and authorize permissions.  
7. Copy the generated **Web App URL** (e.g., https://script.google.com/macros/s/.../exec).  
8. In the PLPA Portal, navigate to **GAS & Cloud Database**, paste the URL into the endpoint box, and click **Save Link** & **Test Sync**.

## **🤖 Gemini 3 Flash AI Tutor Integration**

The portal includes a live AI Study Tutor powered by Google's gemini-3-flash-preview model.

* **Function:** You can ask any question on Secretariat Instructions, PPRA procurement regulations, note-sheet drafting, or request custom scenario questions.  
* **API Key:** Leave the key field blank if running in an automated runtime environment, or paste your Gemini API Key from Google AI Studio directly into the field in the **Gemini AI Tutor** tab.

## **📂 Key Features Overview**

* **50 MCQ Practice Bank:** Covers Secretariat Instructions, GFR/PPRA Procurement, PLPA Border Port Logistics (Torkham, Chaman, Taftan, Sost), MS Office shortcuts, and official English drafting.  
* **Timed Mock Exam:** 25 random questions under a 25-minute timer with realistic scoring.  
* **Government Typing Simulator:** 6 official note-sheet/memo drafting passages with auto-finish upon typing completion and net WPM analytics.  
* **Triple-Expanded Study Hub:** 6 structured modules covering government conduct rules, file classification, e-Office (OAS), and bidding procedures.

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABUAAAAYCAYAAAAVibZIAAAAoUlEQVR4XmNgGAWjYGCBgoICh5ycXJqoqCgPuhwlgFFeXr4VaLAxugRFAGQg0OBeIJMFXY4SwAgMhgKg4XEgNrokGAAVCABtliQFKykpAc2Umw9kT1ZRUeFDN5MsICsrawI0cLW0tLQMuhxZAGiQMNDAxYqKivLocmQDoIFZwCCLQBcnG4DSKdDQqTIyMtLocpQARnV1dV4QjS4xCkYBjQAAvNgWekn9kccAAAAASUVORK5CYII=>