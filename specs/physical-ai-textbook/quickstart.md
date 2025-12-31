# Quickstart Guide: Physical AI & Humanoid Robotics Textbook

## Prerequisites

- Node.js (version 18 or higher)
- npm or yarn package manager
- Git
- GitHub account (for deployment)

## Setup Instructions

### 1. Clone or Initialize the Repository

```bash
# If starting fresh:
npx create-docusaurus@latest myAIBOOK classic --typescript
cd myAIBOOK

# If cloning existing repository:
git clone <repository-url>
cd myAIBOOK
npm install
```

### 2. Install Additional Dependencies

```bash
npm install @docusaurus/module-type-aliases @docusaurus/tsconfig @docusaurus/types
npm install @docusaurus/preset-classic
npm install @mdx-js/react
```

### 3. Set Up Directory Structure

```bash
mkdir -p docs/module-{01..04}/week-{01..13}

# Create module directories according to curriculum
mkdir -p docs/module-01/week-{01..05}  # Module 1: ROS 2 (Weeks 1-5)
mkdir -p docs/module-02/week-{06..07}  # Module 2: Simulation (Weeks 6-7)
mkdir -p docs/module-03/week-{08..10}  # Module 3: Isaac (Weeks 8-10)
mkdir -p docs/module-04/week-{11..13}  # Module 4: VLA (Weeks 11-13)
```

### 4. Configure Docusaurus

Update `docusaurus.config.ts` with the following settings:

```ts
// docusaurus.config.ts
import {themes as prismThemes} from 'prism-react-renderer';

/** @type {import('@docusaurus/types').Config} */
const config = {
  title: 'Physical AI & Humanoid Robotics Textbook',
  tagline: 'A comprehensive guide to embodied intelligence',
  favicon: 'img/favicon.ico',

  // Set the production url of your site here
  url: 'https://your-username.github.io',
  // Set the /<base> pathname under which your site is served
  // For GitHub Pages, this is usually /<repository-name>/
  baseUrl: '/myAIBOOK/',

  // GitHub pages deployment config
  organizationName: 'your-username', // Usually your GitHub org/user name
  projectName: 'myAIBOOK', // Usually your repo name
  deploymentBranch: 'gh-pages', // Branch that GitHub Pages will deploy from

  onBrokenLinks: 'throw',
  onBrokenMarkdownLinks: 'warn',

  // Even if you don't use internationalization, you can use this field to set
  // useful metadata like html lang. For example, if your site is Chinese, you
  // may want to replace "en" with "zh-Hans".
  i18n: {
    defaultLocale: 'en',
    locales: ['en'],
  },

  presets: [
    [
      'classic',
      /** @type {import('@docusaurus/preset-classic').Options} */
      ({
        docs: {
          sidebarPath: './sidebars.ts',
          // Please change this to your repo.
          // Remove this to remove the "edit this page" links.
          editUrl:
            'https://github.com/your-username/myAIBOOK/tree/main/',
        },
        blog: false, // Disable blog for textbook
        theme: {
          customCss: './src/css/custom.css',
        },
      }),
    ],
  ],

  themeConfig:
    /** @type {import('@docusaurus/preset-classic').ThemeConfig} */
    ({
      // Replace with your project's social card
      image: 'img/docusaurus-social-card.jpg',
      navbar: {
        title: 'Physical AI Textbook',
        logo: {
          alt: 'Physical AI Logo',
          src: 'img/logo.svg',
        },
        items: [
          {
            type: 'docSidebar',
            sidebarId: 'tutorialSidebar',
            position: 'left',
            label: 'Textbook',
          },
          {
            href: 'https://github.com/your-username/myAIBOOK',
            label: 'GitHub',
            position: 'right',
          },
        ],
      },
      footer: {
        style: 'dark',
        links: [
          {
            title: 'Content',
            items: [
              {
                label: 'Module 1: ROS 2',
                to: '/docs/module-01/week-01',
              },
              {
                label: 'Module 2: Simulation',
                to: '/docs/module-02/week-01',
              },
              {
                label: 'Module 3: Isaac',
                to: '/docs/module-03/week-01',
              },
              {
                label: 'Module 4: VLA',
                to: '/docs/module-04/week-01',
              },
            ],
          },
          {
            title: 'Community',
            items: [
              {
                label: 'Stack Overflow',
                href: 'https://stackoverflow.com/questions/tagged/docusaurus',
              },
              {
                label: 'Discord',
                href: 'https://discordapp.com/invite/docusaurus',
              },
            ],
          },
          {
            title: 'More',
            items: [
              {
                label: 'GitHub',
                href: 'https://github.com/your-username/myAIBOOK',
              },
            ],
          },
        ],
        copyright: `Copyright © ${new Date().getFullYear()} Physical AI & Humanoid Robotics Textbook. Built with Docusaurus.`,
      },
      prism: {
        theme: prismThemes.github,
        darkTheme: prismThemes.dracula,
      },
    }),
};

export default config;
```

### 5. Set Up Navigation

Create `sidebars.ts` to reflect the 4 modules and 13 weeks curriculum structure:

```ts
// sidebars.ts
import type {SidebarsConfig} from '@docusaurus/plugin-content-docs';

/**
 * Creating a sidebar enables you to:
 - create an ordered group of docs
 - render a sidebar for each doc of that group
 - provide next/previous navigation

 The sidebars can be generated from the filesystem, or explicitly defined here.

 Create as many sidebars as you want.
 */
const sidebars: SidebarsConfig = {
  // By default, Docusaurus generates a sidebar from the docs folder structure
  tutorialSidebar: [
    {
      type: 'category',
      label: 'Module 1: Theory of Physical AI',
      items: [
        {
          type: 'category',
          label: 'Week 1: Foundations of Embodied Intelligence',
          items: ['module-01/week-01/index'],
        },
        {
          type: 'category',
          label: 'Week 2: Sensor Systems',
          items: ['module-01/week-02/index'],
        },
        {
          type: 'category',
          label: 'Week 3: ROS 2 Architecture',
          items: ['module-01/week-03/index'],
        },
        {
          type: 'category',
          label: 'Week 4: ROS 2 Nodes and Topics',
          items: ['module-01/week-04/index'],
        },
        {
          type: 'category',
          label: 'Week 5: ROS 2 Packages and Launch Files',
          items: ['module-01/week-05/index'],
        },
      ],
    },
    {
      type: 'category',
      label: 'Module 2: Simulation Environments',
      items: [
        {
          type: 'category',
          label: 'Week 6: Gazebo Simulation',
          items: ['module-02/week-01/index'],
        },
        {
          type: 'category',
          label: 'Week 7: URDF and SDF Formats',
          items: ['module-02/week-02/index'],
        },
      ],
    },
    {
      type: 'category',
      label: 'Module 3: Hardware Integration',
      items: [
        {
          type: 'category',
          label: 'Week 8: NVIDIA Isaac SDK',
          items: ['module-03/week-01/index'],
        },
        {
          type: 'category',
          label: 'Week 9: AI-Powered Perception',
          items: ['module-03/week-02/index'],
        },
        {
          type: 'category',
          label: 'Week 10: Sim-to-Real Transfer',
          items: ['module-03/week-03/index'],
        },
      ],
    },
    {
      type: 'category',
      label: 'Module 4: Applications',
      items: [
        {
          type: 'category',
          label: 'Week 11: Humanoid Robot Kinematics',
          items: ['module-04/week-01/index'],
        },
        {
          type: 'category',
          label: 'Week 12: Manipulation and Grasping',
          items: ['module-04/week-02/index'],
        },
        {
          type: 'category',
          label: 'Week 13: Conversational Robotics',
          items: ['module-04/week-03/index'],
        },
      ],
    },
  ],
};

export default sidebars;
```

### 6. Create Content Templates

Create a standardized MDX template for chapters with Learning Outcomes, Prerequisites, and Core Concepts sections:

```mdx
---
title: {Title of the Chapter}
---

# {Title of the Chapter}

## Learning Outcomes

After completing this chapter, you will be able to:
- [Learning outcome 1]
- [Learning outcome 2]
- [Learning outcome 3]

## Prerequisites

Before starting this chapter, you should:
- [Prerequisite 1]
- [Prerequisite 2]

## Core Concepts

[Main content of the chapter]

## Exercises

[Practical exercises for students]

## Summary

[Key takeaways from the chapter]

## Further Reading

[Additional resources for deeper understanding]
```

### 7. Implement CI/CD

Create `.github/workflows/deploy.yml` for automated deployment to GitHub Pages:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test-deploy:
    if: github.event_name != 'push'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
          cache: npm

      - name: Install dependencies
        run: npm ci
      - name: Test build website
        run: npm run build

  deploy:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
          cache: npm

      - name: Install dependencies
        run: npm ci
      - name: Build website
        run: npm run build

      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./build
          # The following lines assign commit authorship to the official
          # GH-Actions bot for deploys to `gh-pages` branch:
          # https://github.com/actions/checkout/issues/13#issuecomment-724415212
          # The GH actions bot is used by default if you didn't specify the two fields.
          # You can swap them out with your own user credentials.
          user_name: github-actions[bot]
          user_email: 41898282+github-actions[bot]@users.noreply.github.com
```

### 8. Add Accessibility Features

Ensure WCAG 2.1 AA compliance by:
- Using proper heading hierarchy (H1, H2, H3, etc.)
- Adding alt text to all images
- Ensuring sufficient color contrast
- Making all functionality keyboard accessible
- Providing captions for audio content

### 9. Run the Development Server

```bash
npm run start
```

This will start a local development server at http://localhost:3000 where you can preview your changes.

### 10. Build and Deploy

To build the static site:
```bash
npm run build
```

The site will be built in the `build` directory and automatically deployed to GitHub Pages via the GitHub Actions workflow when pushed to the main branch.