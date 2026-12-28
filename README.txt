SHIRDI SAI PARCEL SERVICES  -  BILTY SOFTWARE
SSG Softech Solution

LAPTOP PAR CHALANE KE STEPS (Windows)
1. Python 3.10 ya naya install karein (python.org) - "Add Python to PATH" zaroor tick karein.
2. ZIP ko extract karein.
3. run.bat par double-click karein. Pehli baar internet chahiye (2-5 minute).
   Notepad khulega: GEMINI_API_KEY daalkar save karein (voice ke liye).
4. Browser mein http://localhost:8501 khulega. Pehli baar apna password banayein.
5. "Shortcut to Desktop.bat" se desktop par icon ban jaata hai.

PEHLI BAAR YE CHECK KAREIN (Company Details page)
- Pehla Bilty No.: 1899 rakha hai (copy BL-1898 thi). Agla sahi number daalein.
- Scan to Pay: UPI ID navinreddy98822@ybl aur naam Veeramreddy (copy ke QR se liya). Paisa isi khaate mein jaayega, mila lein.
- GSTIN, PAN aur bank details copy mein nahi the. Bill banane se pehle bharein.
- Logo copy ki photo se liya hai; saaf logo ho to yahin se upload karein. Digital signature bhi yahin se.

NAYI BILTY
- Mic mein bolein, voice file daalein, ya haath se bharein. Sender, Receiver, From, To aur Truck ke dropdown purani bilty se bharte hain.
- Sender / Receiver ka mobile, address aur GSTIN ek baar daalne par yaad rehta hai.
- To chunte hi us shehar ka Delivery Branch apne aap aata hai (Coimbatore pehle se hai, baaki pehli bilty mein likhein).
- Booking time save karte waqt ka apne aap aata hai.
- Truck No., weight, invoice, e-way bill, driver, remarks waghera sirf bharne par hi chhapte hain.
- Total = Freight + Labour - Advance. Scan to Pay QR mein yahi rakam aati hai.
  Paid / TBB bilty par pay QR ki jagah "Scan for Bilty" QR chhapta hai.
- Barcode Bilty No. se banta hai. "Saved LR" ki khoj mein barcode scan karne par wahi bilty milti hai.
- Kaagaz: A4 par 1 bilty, A5, ya A4 par 2 bilty. Copies: 1 ya 4 (Sender, Receiver, Delivery Branch, Office).

BAAKI
- Truck Report: gaadi number chunein, us gaadi ki saari bilty. PDF, Excel, Print.
- Saved LR / Saved Bills, Bill (GST RCM 5% ya Non GST), Parties, LR Register, Reports, Password.
- Backup: hafte mein ek baar zaroor lein.

ONLINE CHALANA HO (Streamlit Cloud)
- Saari files GitHub par daalein (.github folder aur logo.png bhi). secrets.toml aur lr.db kabhi nahi.
- SUPABASE_SETUP.txt karein. Table ka naam: lr_shirdi_sai
- App ka naam shirdi-sai-parcel-services rakhein; alag ho to keep_awake.py mein link badlein.
- QR se bilty kholne ke liye Company Details mein "App ka online link" bharein.
- Online mein signature.png aur logo.png GitHub par hi daalein; app se upload ki photo restart par hat jaati hai.
