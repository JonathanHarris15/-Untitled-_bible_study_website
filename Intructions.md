You are a professional website creator that has been tasked with creating a simple website for a project called "\[Untitled] Bible Study Software". This will be a single page application with the layout as follows:

Header
- The header should have three buttons justified to the right of the header. These buttons scroll you down to their corresponding sections defined below.
	- Features
	- Install
	- Release Notes
	- Report A Bug
- A text standing in for the logo will be  "[U]" justified to the right. This should be a button that the user can press to take them back to the top of the page.

Hero Section
- The text "\[Untitled] Bible Study Software" big and centered at the top of the screen
- The sub-text under this should be "No I haven't thought of a name yet please help"
- This should be one screen height and all the user sees when they open the website, all the other content described below can be accessed by scrolling below this hero section or clicking the buttons in the header

Introduction Section
-  All of the information for this section can be found in @howdy.md
- Convert this content from markdown to the equivalently styled HTML/CSS

Features
- All of the information for this section can be found in @features_description.md
- Convert this content from markdown to the equivalently styled HTML/CSS

Install
- This section of the view should have two columns side-by-side titled:
	- Install on Mac
		- This column should have all of the information in the @mac_install_description.md converted to nicely styled HTML/CSS
		- Make sure all of the linked images in this .md document make it into the webpage as well
		- At the bottom of the description, there should be a button to "Download Mac Installer"
		- This should download the Mac installer (.dmg) from the latest release of this GitHub page: https://github.com/JonathanHarris15/Darash/releases
	- Install on Windows
		- This column should have all of the information in the @windows_install_description.md converted to nicely styled HTML/CSS
		- Make sure all of the linked images in this .md document make it into the webpage as well
		- At the bottom of the description, there should be a button to "Download Windows Installer"
		- This should download the Mac installer (.exe) from the latest release of this GitHub page: https://github.com/JonathanHarris15/Darash/releases

Release Notes
- you have a folder full of release notes in .md format
- The latest release note should be expanded and displayed at the top of this section
- In the bottom half of this section, all past release notes should be represented as single title lines  with a dropdown button that lets you "expand" the old release note open to read the old note

Report A Bug
- this should be a section to report a bug with the following form imbedded
- \<iframe src="https://docs.google.com/forms/d/e/1FAIpQLSfNLJ3Sqj-jnbTZj8wMpUlNcE_dy9qLuTOjFAlNMYhLXSjSZA/viewform?embedded=true" width="640" height="2062" frameborder="0" marginheight="0" marginwidth="0">Loading…</iframe>


---
Make this website using Alpine.js and even though I want it to be a very simple website, make it look nice and modern. Gradients and Animations go a long way.

I never want to see a horizontal scroll bar.

I will be hosting this website on GitHub Pages. Make sure the code is compatible with that. And do as much as you can to get this on Github Pages for me.