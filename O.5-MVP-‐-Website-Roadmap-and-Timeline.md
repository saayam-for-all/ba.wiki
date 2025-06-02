## Proposed Release Date: May 31, 2025. <span style="color: red;">Delayed to June 31st</span>

## Project: [0.5 MVP](https://github.com/orgs/saayam-for-all/projects/22/views/1)

# Overview

This document outlines the project plan and timeline for developing 8 core pages of our organizations's website. It breaks down how we scheduled the work, what the dependencies are, and how long it will take using the Critical Path Method (CPM) to estimate the overall time and identify important steps that can't be delayed.

## Pages to be Developed:
1. Home Page
2. About Us
3. Contact Us
4. Our Team
5. Collaboration Page
6. How we Operate
7. Donate
8. SiteMap
<br>

The front-end team has estimated that:
* Each page will take 7 days to build.
* Out of 7 days, 4 days are actual work and 3 days are slack time (buffer) in case of revisions or unforeseen delays.

## Critical Path

We used Critical Path method to,
1. Map out dependencies depicting which pages rely on others.
2. Identify the longest path of dependent tasks that determines the total time.
3. Ensure we know which tasks cannot be delayed without affecting the deployment date.

This is more reliable than estimating everything separately and helps us visually track which parts of the project need more attention.

### Assumptions:
To keep the project organized, we made the following reasonable assumptions based on common website architecture,
1. Home Page comes first, it sets the foundation- navigation, layout. branding and must be ready before the others.
2. About Us, Contact Us, Our Team depends on the Home Page - These pages use shared components from the Home Page, like headers, footers or menus.
3. Collaboration Page and How We Operate depends on About Us - These are extensions of our organization's vision and therefore follow "About Us."
4. Donate Page depends on How We Operate - Donors want to be understood how their money is used before donating.
5. Sitemap comes last - It requires the entire site structure to be ready to reflect accurate navigation.

### Breakdown & Dependencies
<img src="https://github.com/user-attachments/assets/57cc5a12-e6f0-4f3a-b0cc-f86ed87d79f1" width="500"/>

### Project Flow
![Blank document (1)](https://github.com/user-attachments/assets/0fe6301d-7c9b-486e-b3c9-b1b92c1139de)

Critical Path : Home Page -> About Us -> How We Operate -> Donate -> Sitemap = 7+7+7+7+7 = 35 days. (Depicted by the red arrows)

All other paths are shorter and have slack time. These paths can afford minor delays without affecting the deployment date.

## Summary

This web development project intends to provide a complete and easy-to-navigate online presence for our organization by developing eight essential web pages. The goal is to guarantee transparent communication of our mission, team, activities, and chances for involvement, including donations and partnerships. By applying the Critical Path Method, we have outlined the project schedule to improve workflow and guarantee timely completion. The aim is to create a well-designed and user-friendly website that not only educates visitors but also motivates them to take action. This roadmap guarantees a seamless and effective development process by aligning technical execution with organizational objectives, while maintaining transparency for all stakeholders.