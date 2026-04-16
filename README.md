# AppMaker: Template Architecture Builder

AppMaker provides a robust, single-file interactive web template (`app_builder.html`) designed specifically to bridge the gap between product requirements, design system visualization, and AI-driven development.

## Purpose

The primary goal of this tool is to allow developers, founders, and product teams to easily configure the structural, visual, and architectural requirements for a new mobile or web application. Rather than starting from a blank page when interacting with AI coding assistants (like Google Antigravity), this Template Builder acts as an executive dashboard to standardize the input prompt.

By filling out the form, you generate a technically strict, comprehensive layout prompt mapped explicitly to modern Enterprise development practices. 

## Key Features

1. **Design System Engine & Live Preview Playground**
   - **Visual Token Setup:** Configure primary brand colors, interactive interaction colors, and global structural rounding (border radiuses) instantly without writing CSS.
   - **Real-Time Component Sandbox:** As tokens change, a live Storybook-style sandbox displays exactly how primitive elements (Buttons, Inputs, Toggles, Focus Rings, and Surface Cards) will render dynamically.

2. **Project & Requirement Metadata**
   - Provide strict inputs for Application Name, Author, and overall Executive Directives.
   - Attach unstructured raw technical specifications (e.g. JSON Data schemas or API descriptions) which are merged smoothly into the final prompt context window.

3. **Core Architectural Toggles**
   - Toggle common infrastructure modules with one click:
     * Authentication & Security
     * Payment Gateways
     * Dashboard & Analytics
     * Real-time Notifications & Messaging
     * Maps & Location Services

4. **Strict Output Directives**
   - The compiled code strictly commands the AI to use architectural best practices.
   - Enforces the usage of **React Native (Expo)**, **Firebase** (for API & data syncing), and demands strong **Security** implementations (e.g., Firestore Rules).
   - Enforces standardizing workflows to start with a structured **Implementation Plan** prior to generating scaffolding.

## How to use

1. Clone or clone this repository locally.
2. Directly open `app_builder.html` in any modern web browser (no web server needed).
3. Fill out the application details and tune the design tokens on the left sidebar.
4. Preview the resulting UI component logic in the right sandbox.
5. Click **"Compile Prompt Architecture"** at the bottom.
6. A modular, highly-opinionated markdown prompt is dynamically created. Copy and paste it to Google Antigravity (or another generative AI IDE) to act as your lead Staff Architect.

## Tech Stack Note

This builder runs locally on raw standard web technologies (HTML, CSS variables, and Vanilla JavaScript). All transient states are locally cached using `localStorage`, reducing the chances of losing your active template draft upon accidental tab refreshes.
