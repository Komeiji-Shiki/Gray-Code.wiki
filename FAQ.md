# Frequently Asked Questions (FAQ)

[简体中文](FAQ-zh-CN) · [Home](Home)

---

### Q1: Does GrayCode 2.0 require VS Code?
**No**. GrayCode 2.0 is a fully standalone desktop application with its own file navigation, diff inspection, editor, and terminals. Installers and portable packages work out of the box.

---

### Q2: What is the difference between the Portable and Installer editions?
- **Portable Edition**: Self-contained with configuration stored in `portable-data`, ideal for USB drives and portable setups.
- **Installer Edition**: Installs to `%LOCALAPPDATA%`, creates start menu shortcuts, and supports in-app automatic updates.

---

### Q3: How do I switch between regular chat and project coding?
- Use **Chat Mode** for general inquiries, where GrayCode uses a lightweight isolated environment.
- Use **Code Mode** for project engineering, selecting your target repository in the workspace selector.

---

### Q4: How do I open files or projects in Windows File Explorer?
Right-click any file or directory in the file explorer and choose **"Reveal in File Explorer"**.

---

### Q5: What should I check when encountering model errors?
1. Check your network and proxy settings.
2. Verify that your API Key is valid and has sufficient quota.
3. Ensure the configured Model ID matches your provider's specification.
4. Open the **Diagnostics** panel to view detailed request payloads and error responses.
