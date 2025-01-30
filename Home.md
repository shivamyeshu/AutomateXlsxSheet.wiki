# 📄 Resume Generator Wiki

## Overview
This project automates resume generation from an Excel sheet containing user details. It reads the data, fills a template, and exports a professional resume in PDF/HTML format.

### 📌 Features
 **Bulk Resume Generation** – Create multiple resumes at once.
 **Dynamic Formatting** – Adjusts sections based on available user data.
 **Customizable Templates** – Modify the resume layout easily.
 **Export as PDF/HTML** – Saves in various formats for sharing.

### 🛠️ Setup & Installation
#### Clone the Repository:
```sh
git clone https://github.com/shivamyeshu/AutomateXlsxSheet.git
```

#### Install Dependencies:
```sh
npm install
```

#### Run the Application:
```sh
npm start
```

### Folder Structure
```bash
resume-generator/
│── templates/         # Handlebars resume templates
│── data/              # Excel files containing user info
│── output/            # Generated resumes
│── src/               # Main script files
│── .gitignore         # Ignored files
│── package.json       # Dependencies
│── README.md          # Project documentation
```

### 📝 Usage
1. Add your Excel file (`data/students.xlsx`) with columns like Name, Email, Skills, Experience.
2. Run the script to generate resumes.
3. The resumes will be saved in the `output/` folder.

### Issues |Improvements
- **Empty Sections:** Auto-hide sections if no data is available.
- **Overflow Handling:** Ensure formatting stays clean for users with more details.
- **More Templates:** Add different resume styles.

### Contributing
Feel free to fork the repo, make improvements, and submit a pull request! 🚀
```
