# Description
This sprint focuses on refining, validating, and implementing the proposed mobile app solution while adhering to best design and development practices. The sprint is structured as follows:

* UI/UX Design and Validation (MS5)

* Initial Development/ Native Development (MS6)

* Architectural Design and Patterns (MS7)

# Sprint 2 - Final Deliverable
## 1. Implemented Business Questions
## 2. Analytics Pipeline
## 3. Architectural design
### 3.1 Context Model
<img width="1968" height="1197" alt="image" src="https://github.com/user-attachments/assets/6e5a1faf-6383-41f5-ad2c-cd061ce8e59a" />

Para mejor visualizacion: https://app.diagrams.net/#G11OHh-qgHkkVC53CNCePinYaHOHi3FVtJ#%7B%22pageId%22%3A%22Cl6KH3T8S2_ZWt8yjlgH%22%7D

El diagrama de contexto presenta a UniMarket como una aplicación móvil que permite a estudiantes universitarios comprar, vender o donar ropa de segunda mano dentro de la comunidad universitaria. El sistema interactúa principalmente con dos actores externos: los estudiantes, quienes utilizan la plataforma para publicar y explorar prendas, y el administrador, encargado de gestionar usuarios y moderar publicaciones. Para su funcionamiento, la plataforma se integra con servicios externos como autenticación mediante Firebase Authentication, procesamiento de pagos a través de Mercado Pago, almacenamiento de imágenes, reconocimiento automático de prendas y servicios de notificaciones push. Además, la información de usuarios, prendas y transacciones se almacena en una base de datos central, que permite gestionar los datos de la plataforma de manera eficiente.

### 3.2 Domain Model
<img width="792" height="1330" alt="Domian Diagram drawio (1)" src="https://github.com/user-attachments/assets/c36a874e-0aac-45f9-8ed1-807ff381b2c1" />

This domain model of UniMarket represents the core entities and relationships that support the platform’s goal of enabling university students to easily buy, sell, or donate second-hand clothing within a trusted campus community. At the center of the model is the UserProfile, which stores user information such as name, university, rating, transactions, avatar, and experience points (XP). Each user accumulates XP through activities recorded as ActivityItem, allowing the system to track user interactions and support gamification features such as Levels and ProfileBadges, which reward sustainable actions and engagement within the platform. The UserActivity entity records the user’s most recent interaction, enabling context-aware features like activity tracking and personalized feedback. Users can take on different roles through the Profile specialization, such as Seller or Donor. Sellers can publish multiple Listings, which represent clothing items available for sale or exchange, while donors can publish listings intended for donation. Each listing contains summarized information (name, price, condition, category, style, etc.) and can expand into a detailed ItemDetail entity that includes richer attributes such as AI-generated tags, descriptions, style classification, images, and an AI score that supports smart recommendation features. Additionally, users can manage their active listings through MyListing, which tracks the status and images of items they have published. Overall, the domain structure supports UniMarket’s smart features, such as AI-assisted item descriptions and recommendations, while also enabling gamification and activity tracking that encourage sustainable fashion practices within the university ecosystem.


## 4. List of implemented features 
## 5. Ethics Component