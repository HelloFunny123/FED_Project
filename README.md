# FED_Project

## Project Overview
FED_Project is a final Front-End Development project consisting of a multi-file static website.  
The project demonstrates how to publish a complete website to a public repository on GitHub and deploy it online using GitHub Pages.

Because the project contains multiple assets such as images, fonts, JavaScript libraries, and other large files, Git Large File Storage (Git LFS) is used to manage large files efficiently in the repository.

The website is publicly accessible and deployed directly from the GitHub repository.

---

## Technologies Used

- HTML5  
- CSS3  
- JavaScript  
- Git  
- Git Large File Storage (Git LFS)  
- GitHub  
- GitHub Pages  

---

## Project Structure

The project contains multiple folders and files used to organize the website resources:

```
FED_Project
│
├── index.html
├── README.md
│
├── css
├── js
├── images
├── font
└── vendor
```

Explanation:

- **index.html** – main entry point of the website  
- **css/** – stylesheets for layout and design  
- **js/** – JavaScript scripts for interaction and functionality  
- **images/** – image assets used in the website  
- **font/** – custom fonts used in the design  
- **vendor/** – third-party libraries and dependencies  

---

## Publishing the Project with Git LFS and GitHub Pages

The following steps were used to upload the entire project and publish the website online.

### 1. Create a GitHub Repository

1. Open GitHub  
2. Create a new repository named:

```
FED_Project
```

---

### 2. Clone the Repository

Open terminal and run:

```
cd Desktop
git clone https://github.com/HelloFunny123/FED_Project.git
```

This downloads the repository to the local computer.

---

### 3. Navigate to the Project Folder

```
cd FED_Project
```

---

### 4. Copy Project Files

Copy all website files and folders into the **FED_Project** folder.

Verify the files exist using:

```
dir
```

---

### 5. Add Files to Git

```
git add .
```

---

### 6. Commit the Files

```
git commit -m "LFS"
```

---

### 7. Push Files to GitHub

```
git push origin main
```

After pushing, all project files will appear in the GitHub repository.

---

## Deploying the Website Using GitHub Pages

1. Open the repository on GitHub  
2. Go to **Settings**  
3. Select **Pages** in the sidebar  
4. Change **Branch** from **None → main**  
5. Click **Save**

GitHub will automatically build and deploy the website.

---

## Live Website

Once deployment is complete, the website becomes publicly accessible at:

```
https://hellofunny123.github.io/FED_Project/
```

---

## Conclusion

This project demonstrates the complete workflow of:

- Managing a multi-file web project  
- Uploading large assets using Git LFS  
- Hosting the source code in a public GitHub repository  
- Deploying a static website using GitHub Pages  

This approach allows developers to efficiently publish and share web projects online.
