FORHAD SQL PLAYGROUND — VERSION 1.0

ফাইল:
- index.html: মূল অ্যাপ
- manifest.webmanifest: Android/PWA install তথ্য
- sw.js: App shell cache / service worker
- icon.svg: App icon

ব্যবহার:
1) সব ফাইল একই folder-এ রাখবে।
2) GitHub repository-তে ফাইলগুলো upload করবে।
3) GitHub repository > Settings > Pages > Deploy from a branch > main / root নির্বাচন করবে।
4) প্রকাশিত HTTPS website Android Chrome-এ খুলবে।
5) Chrome menu (⋮) > Install app অথবা Add to Home screen চাপবে।

গুরুত্বপূর্ণ:
- এটি Installable Web App (PWA), Play Store-এর native APK নয়।
- SQL engine sql.js CDN থেকে load হয়; প্রথমবার চালু করতে internet লাগবে।
- Database এই browser/device-এ localStorage-এ থাকে; অন্য device-এ auto-sync হয় না।
- পুরোনো database key forhad_sql_playground_db_v1 রাখা হয়েছে, তাই একই origin-এ পুরোনো app-এর saved database থাকলে নতুন version সেটি load করার চেষ্টা করবে।
- Browser data clear করলে local database মুছে যেতে পারে।
