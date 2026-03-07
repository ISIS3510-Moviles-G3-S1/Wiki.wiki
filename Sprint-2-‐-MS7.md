# 1. Value Proposition of the Solution
UniMarket makes sustainable fashion effortless, trustworthy, and personalized for university students.

We provide a campus-based second-hand clothing platform that reduces the time, effort, and uncertainty associated with buying or selling pre-owned clothes. Through AI-powered automation and smart recommendations, UniMarket transforms sustainable consumption into a convenient, safe, and engaging experience.

**The Value We Deliver**

1. Reduce Effort

* AI-based photo recognition automatically generates tags and listing details.

* Smart recommendations help users find relevant items without long searches.

2. Increase Trust

* Campus-focused community (students only).

* Structured listings with automatic categorization.

* Secure in-app payment system.

3. Personalized Experience

* Recommendations based on style, budget, and sustainability preferences.

* Mascot-driven feedback and small rewards to encourage sustainable actions.

4. Make Sustainability Convenient

* Reduces textile waste.

* Encourages reuse within a trusted university ecosystem.

* Turns sustainable actions into measurable impact.


## 1.1 How Smart Features Generate Value

UniMarket integrates intelligent features that automate tasks, personalize interactions, and improve the overall marketplace experience.

**AI Tagging and Image Recognition**

When users upload a photo of a clothing item, the system automatically detects attributes such as category, color, and style. This reduces the time and effort required to create listings while improving the quality and consistency of item descriptions. As a result, sellers can publish items faster and buyers can search for products more efficiently.

**Smart Recommendations**

The platform analyzes user preferences, browsing behavior, and previous interactions to recommend relevant items. This reduces search friction and increases the likelihood that users will discover clothing that matches their style, size, and budget.

**Mascot Interaction and Feedback**

The UniMarket mascot provides interactive feedback, small rewards, and sustainability tips. This feature increases engagement while reinforcing sustainable behaviors, making the experience more enjoyable and motivating for students.


## 1.2 How Context-Aware System (CAS) Features Generate Value

UniMarket also uses context-aware capabilities to adapt the platform to the user’s environment and situation.

**Campus-Based Context**

The platform verifies that users belong to the university community, creating a trusted environment where students can safely buy and sell items. This reduces perceived risk and increases trust among users.

**Location Awareness for Meetups**

Contextual information about campus locations allows users to coordinate safe and convenient meetups for item exchanges. This simplifies the logistics of second-hand transactions and reduces delivery costs.

**User Context and Preferences**

The system adapts recommendations and interactions based on user preferences, budget, and sustainability interests. By understanding the user's context, UniMarket can deliver more relevant content and features.


# 2. UI/UX Design Details

## 2.1 Colour palette and its rationale
<img width="200" height="200" alt="Black and White Minimalist Fashion Store Logo (1)" src="https://github.com/user-attachments/assets/ab5c9fe2-0504-4f62-9fa4-11f7fef90b13" />



UniMarket’s colour palette is inspired by sustainability, warmth, and campus community. The selected tones reflect environmental consciousness while maintaining a modern, friendly, and trustworthy aesthetic.

The palette consists of:

Muted Teal - #7C9885


<img width="200" height="200" alt="Screenshot 2026-02-22 212147" src="https://github.com/user-attachments/assets/88f27720-7e0a-4ed5-891d-e5b765acb6fb" />

Dry Sage - #B5B682


<img width="200" height="200" alt="Screenshot 2026-02-22 212151" src="https://github.com/user-attachments/assets/cdce6172-9893-418b-82e4-c66b687f0285" />

White Smoke - #F2F2F2


<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/851afc3f-29f9-4495-8a22-81fd9e6d68d8" />


Together, these colours communicate sustainability, approachability, and optimism.

### **1. Muted Teal - #7C9885**

_Role in the UI:_
Muted Teal functions as the primary brand colour. Based on the interface screenshots, it is used in:
* Button backgrounds (Home screen)

* Headings and primary titles

* Navigation elements

* Icons and subtle accents

* Structural UI elements

* Highlighted states in bottom navigation
_Rationale_

Muted Teal represents sustainability, calmness, stability and trust. Unlike a bright green, this muted tone avoids feeling overly environmental or aggressive. It creates a modern, soft foundation that feels natural and grounded, ideal for a sustainable fashion platform. This colour also reduces visual fatigue, provides strong contrast for light typography and feels mature and trustworthy. 

### 2. **Dry Sage - #B5B682**
_Role in the UI:_
Dry Sage acts as the secondary and accent colour. In the screenshots, it appears in:

* Primary call-to-action buttons 

* Highlighted navigation states

* Prices

_Rationale_

Dry Sage reinforces the sustainable theme but introduces warmth and softness. It represents growth, organic materials, natural fibers and eco-conscious fashion. Dry Sage feels handcrafted and authentic, aligning with second-hand and slow fashion values.
### 3.  **White Smoke - #F2F2F2**
_Role in the UI:_ White Smoke is used specifically for secondary text and description content, such as:
* Product descriptions

* Supporting information

* Subtext under titles

_Rationale_

White Smoke functions as a soft, high-contrast neutral for text displayed on darker surfaces. Because it is slightly gray, it reduces visual strain, prevents harsh contrast and creates subtle text hierarchy

## 2.2 Fonts
UniMarket’s typography system is designed to balance modern clarity, warmth, and readability. The combination of Poppins and Manrope creates a clear visual hierarchy while maintaining a friendly and accessible tone aligned with a student-focused sustainability platform.

The system uses:

**Poppins** for headings

**Manrope** for body text and UI content

### 1. Headings - Poppins
`h1, h2, h3, h4, h5, h6 
{ font-family: 'Poppins', sans-serif;
}`


_Role in the UI_

* Page titles

* Section headings

* Product names

* Key highlights (e.g., prices, scores)

_Rationale_

Poppins is a geometric sans-serif typeface with strong structure and modern character. It provides, clear hierarchy, strong visual presence, it is modern, digital-friendly aesthetics and has a clean rounded form that feel approachable. We use it for:

* Hero titles (“Your Campus, Your Closet.”)

* Product names (“Vintage Levi’s Denim Jacket”)

* Section labels (“Browse”, “Seller”, “Description”)

* Poppins establishes brand identity and visual impact.

### 2. Body Text - Manrope
`body {
  @apply bg-background text-foreground;
  font-family: 'Manrope', sans-serif;
}`

_Role in the UI_

* Descriptions

* Product details

* Seller information

* Navigation labels

* General UI text

_Rationale_

Manrope is a highly readable, modern sans-serif designed for digital interfaces. It has great legibility at small sizes, clean spacing, soft curves that feel human and approachable and strong performance across devices. It ensures that longer content, such as product descriptions and AI explanations, remain easy to scan and comfortable to read on mobile screens. Manrope supports usability and accessibility.

## 2.3 Icons and images
Icons and images in UniMarket are designed to enhance usability, reinforce sustainability values, and support intuitive navigation. The visual language prioritizes clarity, simplicity, and consistency to ensure a cohesive user experience across mobile screens.

### Icons
UniMarket uses a minimal, line-based icon system. The icons are, simple and geometric, lightweight and modern,easily recognizable and consistent in stroke width. This ensures visual coherence and avoids unnecessary visual noise. Emojis are used only for the representation of the badge system.

<img width="672" height="101" alt="image" src="https://github.com/user-attachments/assets/29001930-36b0-43bf-810d-4917816cdf70" />

<img width="37" height="49" alt="image" src="https://github.com/user-attachments/assets/8de19559-1792-41e2-9ccd-40b373c21f6a" />

<img width="581" height="488" alt="image" src="https://github.com/user-attachments/assets/db6c6135-8a19-49f8-8bed-f6b3c906a2e1" />


_Role in the UI_

Icons are used to:

* Support navigation (Home, Browse, Sell, Profile)

* Indicate actions (Upload, Edit, Delete, View)

* Communicate states (Success, AI processing, Rewards)

* Reinforce sustainability (leaf, recycle, eco indicators)

_Rationale_

The minimalist icon style was selected to maintain a clean and modern interface, reduce cognitive load, support mobile usability and align with contemporary digital marketplace design.

### Images
Product images are central to the UniMarket experience. They are displayed in card previews, product detail pages, listing creation preview and browse grid layouts.

<img width="300" height="500" alt="image" src="https://github.com/user-attachments/assets/8a46a83f-e8c1-4c1d-9f76-c4b9df640acd" />


Images used are High-quality with rounded corners (to soften the interface) with clean white or neutral backgrounds when possible.

_Role in the UI_

Images serve as the primary decision-making element in the marketplace. They:

* Communicate product quality

* Increase trust between users

* Encourage interaction

* Support sustainability storytelling

Because UniMarket is a fashion platform, visuals are prioritized over dense text. Images are complemented by condition tags (e.g., “Like New”, “Good”), price highlights and eco-reward indicators, this shows that images remain the focal point while the UI structure with supports for clarity and credibility.

## 2.4 UI prototype
The UniMarket UI prototype represents the main user journey within the application. It includes the core screens required to browse, sell, and manage second-hand fashion items in a simple and intuitive way.

The prototype was initially created using Lovable, which allowed us to rapidly design and structure the main user interface screens. After the initial design phase, the project was exported and uploaded to GitHub in order to extend its functionality and implement additional features beyond the original prototype capabilities. The project was uploaded to GitHub Pages on the following link:

[Prototype](https://sofiavasqueztoro.github.io/Prototipe-UniMarket/)

Instructions to open:

To properly visualize the mobile layout, you have to do right click and select inspect. On the upper left side, click the dimensions and select any mobile phone display.


<img width="400" height="972" alt="image" src="https://github.com/user-attachments/assets/e2e6c8de-49aa-49fe-8cf3-29c01745d441" />



This ensures that the interface is displayed as intended in its mobile-first format.

<img width="500" height="600" alt="image" src="https://github.com/user-attachments/assets/3c470e3f-6a1e-4165-9acb-a869531808f6" />



Key Screens Include:

**1. Home Screen:** The entry point of the app. It displays the brand message, featured content, and provides quick access to browsing items. It also includes the bottom navigation bar for accessing other sections.

**2. Browse Screen:** Allows users to explore available items. It displays products in a grid format with images, price, and condition tags. Users can scroll, search, and select items to view more details.

**3. Product Detail Screen:** This screen shows complete information about a selected item, including:

* Product image

* Title and price

* Condition and category

* Seller information

* Item description

* Action button (Buy, Swap, or Donate)

**4. Sell / Create Listing Screen:** The Sell screen allows users to upload and publish an item. It includes:

* Photo upload (drag-and-drop or file selection)

* AI tagging simulation

* Input fields (title, price, size, color, etc.)

* Condition selector

* Exchange type selection (Sell, Swap, Donate)

* Live preview of the listing

**5. Profile Screen:** Displays user information and activity. It includes:

* User avatar and rating

* XP points and level progress

* Badges and rewards

* Activity feed

* User’s active and sold listings

**6. Navigation System:** The application uses a bottom navigation bar to access the main sections: Home, Browse, Sell and Profile

This structure ensures users can easily navigate between core functionalities.

## 2.5 Navigational patterns

**Bottom tab Navigation**

We are using a bottom navigation bar that has 4 main icons and therefore, functionalities: 
* Home: Going to the main page of the app -> the house icon
* Browse: Searching for specific items that are being sold -> the magnifying glass icon
* Create: upload or take a picture -> the big center + button
* Listing: goes to all the items a user has uploaded -> the list icon
* Profile: go to the profile of each of the users -> the person icon

<img width="421" height="108" alt="image" src="https://github.com/user-attachments/assets/8be28cc1-fa0a-4a4b-8a30-e30afd53c70f" />

The application implements a persistent bottom tab navigation pattern to provide immediate access to its core sections: Home, Browse, Create/List, Listings, and Profile. This design decision prioritizes speed, predictability, and user friendly interaction, which are essential in mobile-first interfaces. By keeping the primary sections visible at all times, the system reduces cognitive load and eliminates the need for hidden menus or complex hierarchies.

**Center action button**

This is a shortcut in the bottom navigation bar, it encapsulates the main function of our application that is uploading the items to sell. It is the biggest button in the navigation bar and has a different color from the other icons. 

<img width="80" height="75" alt="image" src="https://github.com/user-attachments/assets/5ef92d13-8af6-4c38-bda6-2ecb86505541" />

The central action button represents the prioritization of content creation within the application. By visually emphasizing the “List an Item” function, the design communicates that the priority of the application in the content the users have to share. This pattern reduces friction for high-value actions and encourages participation by making the creation process immediately accessible from any screen. 

**Stack for listing the items**

The application wanted to show the items as a stack, the different items are listed as a scrollable stack that helps the user to visualize all of the items in the same page. This is a hierarchical content model because the app has many items and each item has their own information. 

<img width="405" height="521" alt="image" src="https://github.com/user-attachments/assets/4056eb39-d7cd-4b93-b33d-de6ef6c66c73" />

The application employs a hierarchical, stack-based navigation pattern for item exploration. Users move from a grid-based overview of listings to a detailed item page, allowing content to be progressively disclosed. This design choice prevents information overload at the browsing level while enabling immersive detail views when needed.

**Home with indexed functionalities**

The home page shows the main functionalities of the application such as browsing for items, selling, donating or swaping. This allows the user to every time they enter to the application take a decision of using a functionality in the app. 

<img width="399" height="187" alt="image" src="https://github.com/user-attachments/assets/ae0a5143-406f-4db8-8ca4-9e75773160be" />

The home screen functions as a navigational hub, presenting multiple calls-to-action such as Browse, Start Selling, Donate, and Swap. This design decision supports diverse user intentions by providing structured entry points into different functional flows. Rather than assuming a single primary goal, the interface acknowledges that users may approach the platform as buyers, sellers, donors, or swappers.


# 3 Native Prototype Flutter

https://github.com/ISIS3510-Moviles-G3-S1/UniMarket-Dart.git


<img width="400" height="800" alt="Screenshot 2026-03-06 211022" src="https://github.com/user-attachments/assets/09101848-8de9-4bb4-8c5b-ee2f18889c12" />
<img width="400" height="800" alt="Screenshot 2026-03-06 211031" src="https://github.com/user-attachments/assets/151fdf5b-7365-47a4-888a-a9bfc6160ed2" />
<img width="400" height="800" alt="Screenshot 2026-03-06 211037" src="https://github.com/user-attachments/assets/cd4868f2-2b69-4ded-a1c1-6e2943de722b" />
<img width="400" height="800" alt="Screenshot 2026-03-06 211044" src="https://github.com/user-attachments/assets/73e59bf9-bf08-48e9-91de-9d47abc0dfd7" />
<img width="400" height="800" alt="Screenshot 2026-03-06 211050" src="https://github.com/user-attachments/assets/a5fb440c-11c7-4f1e-9267-e7b1c45fae65" />
<img width="400" height="800" alt="Screenshot 2026-03-06 211059" src="https://github.com/user-attachments/assets/65df1fd2-b2b1-488d-89f8-ea70f59349e5" />
<img width="400" height="800" alt="Screenshot 2026-03-06 211105" src="https://github.com/user-attachments/assets/00cb19e5-da5d-493b-9a86-0208ca0d46b7" />


# 4 Native Prototype Swift

https://github.com/ISIS3510-Moviles-G3-S1/UniMarket-Swift.git

<img width="392" height="779" alt="image" src="https://github.com/user-attachments/assets/de7bfeeb-df7a-4c63-b2cc-dd858b3bfb75" />

<img width="388" height="780" alt="image" src="https://github.com/user-attachments/assets/a76f4b60-8653-493d-8a63-dc8da3f15e9d" />

<img width="379" height="781" alt="image" src="https://github.com/user-attachments/assets/a5f01ccd-f642-4c21-86dc-a3f92576e476" />

<img width="381" height="782" alt="Screenshot 2026-03-06 at 8 13 49 PM" src="https://github.com/user-attachments/assets/ca594d22-7848-4d0d-a522-ae0661dc1762" />

<img width="385" height="768" alt="image" src="https://github.com/user-attachments/assets/fc03c5c9-0a41-4117-9838-9ca00c880aab" />

<img width="377" height="770" alt="image" src="https://github.com/user-attachments/assets/4af504d1-efdb-46a9-8c5b-c82f4a2c26e1" />

<img width="383" height="772" alt="image" src="https://github.com/user-attachments/assets/7fcdad20-62cf-4e9d-b3cb-4174536f84b9" />
