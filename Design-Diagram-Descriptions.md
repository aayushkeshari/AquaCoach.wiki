# Design Diagram Descriptions

## Diagram Conventions
- **Green boxes** represent internal AquaCoach subsystems.
- **Blue boxes** represent external services (weather API, HealthKit).
- **Orange boxes** represent outputs (notifications, dashboards).
- **Rounded boxes** indicate OS-level or third-party components.
- **Arrows** represent data flow or event signaling.

---

## D0 – High-Level System Architecture
Shows how user input, environmental data, and system logic interact:
- User inputs → Intake Manager  
- Weather API / HealthKit → External Data Interface  
- Core logic → Goal Calculator + Reminder Engine  
- Outputs → Notifications + Insights

---

## D1 – Subsystem Architecture
Subsystems include:
- **UI Layer**  
- **User Profile Manager**  
- **Intake Manager**  
- **Goal Calculator**  
- **Reminder Engine**  
- **Local Data Storage**  
- **Health Sync Module**  
- **Visualization Engine**

---

## D2 – Detailed Data Flow
Shows precise flow:
- UI → Validation → Storage  
- Weather/Health Data → Goal Engine  
- Goal Engine → Reminder Engine  
- Reminder → OS-level Notification  
- Storage → Analytics → Visualization → User  
