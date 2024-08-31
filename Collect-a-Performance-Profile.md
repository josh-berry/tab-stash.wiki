# Problem

Tab Stash is running slowly for some reason, and you want to investigate the technical reason for this, or you've been asked to collect a profile to help troubleshoot the issue.

# Explanation

Firefox includes tools to troubleshoot performance issues with webpages and extensions. The most detailed and helpful way to collect this information is by collecting a performance profile and sharing a link to the profile in your issue. You can learn more about the Firefox Profiler by reading [its technical documentation](https://profiler.firefox.com/docs/#/).

Profiles can be collected in such a way as to avoid sharing any personal information (such as the websites you visit or the contents of your stash). The instructions below will help you with this process.

# Solution

To collect a performance profile:

1. Right-click on the Tab Stash icon in your Firefox toolbar or extensions menu, and choose "Show Stashed Tabs in a Tab". This will open Tab Stash in a new page in your browser.

2. Right-click anywhere in the Tab Stash page and choose "Inspect". This will open the Firefox web inspector at the bottom of the page.

3. Choose the "Performance" tab in the inspector.

   <img width="1069" alt="Screenshot 2024-08-31 at 12 28 58" src="https://github.com/user-attachments/assets/aaaf8752-2188-4c32-b955-d101826eab6d">

4. Choose the "Web Developer" settings, and click "Start Recording".

   <img width="491" alt="Screenshot 2024-08-31 at 12 25 33" src="https://github.com/user-attachments/assets/9ede033c-43cc-4174-81cc-8c636143d6c7">

5. Reproduce your issue in the Tab Stash tab while the profiler is recording.

6. Once you have finished reproducing your issue, click "Capture Recording". This will open the profile page in a new tab.

   <img width="465" alt="Screenshot 2024-08-31 at 12 30 05" src="https://github.com/user-attachments/assets/22972e2d-0fff-478f-85d3-6863e3b5f4d3">

7. Upload the profile to Mozilla by clicking the "Upload Local Profile" button in the upper-right corner of the profile page. **Make sure to set the options exactly as shown in the screenshot.** Turning on the wrong options may expose your personal information, and turning off the wrong options may leave important information out of the uploaded profile. Once the options are set correctly, click the "Upload" button.

   <img width="538" alt="352853403-2aeb86c2-6f18-4602-b90a-f761605fb2b5" src="https://github.com/user-attachments/assets/91e32cc1-a0df-4350-95c4-5bec3aee2efd">

8. Firefox will generate a shareable link to the profile. Copy this link and include it in your issue.

   <img width="354" alt="Screenshot 2024-08-31 at 12 34 51" src="https://github.com/user-attachments/assets/8b4eceb3-9d7f-4137-8882-1ae017ca46ae">
