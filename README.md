# CMP 241 | Lab Setup Practice

Do this ungraded practice before **Module 4: Table Creation — Lab Assignment 1**. It is a setup check, not the first graded lab.

1. In Blackboard, open **Before Lab 1: CCM Server and VS Code Setup**. Follow that handout to sign into the CCM ITLabs virtual desktop, install DataNest, and set up your assigned MySQL connection.
2. On this GitHub page, select **Use this template → Create a new repository**. Choose your own account, name the copy `CMP241-Lab-Setup-Practice`, and keep your practice copy **Private**.
3. In VS Code inside ITLabs, press **Ctrl+Shift+P**, run **Git: Clone**, paste the HTTPS URL from **Code** on your copy, choose a folder, and open it. Sign into GitHub when prompted.
4. Open `connection-check.sql`. In DataNest, connect to your own CCM MySQL database, open **New Query**, copy in the query and select **Run**. You should see one row: `connection_ok = 1`. This test does not create or change tables.
5. Change the practice comment in `connection-check.sql` to say the test worked. Save the file. In **Source Control**, stage only that file, commit it with the message **Complete setup check**, then select **Sync Changes** (or **Push**). Refresh GitHub and verify the change appears in your copy.

No submission is required for this practice. Do not commit passwords, saved connection profiles, or real data. If you hit an error, share the error text with your instructor after removing your credentials and any private information.

When AI is allowed, follow the [CMP 241 AI-use policy](AI-Use-Policy.md). Use Copilot Chat in Ask mode for guidance, not solutions.
