# Product Blueprint

| Information | Value |
|-------------|-------|
| **Document** | Product Blueprint |
| **Version** | 1.0 |
| **Status** | In development |
| **Purpose** | Mapear a evolução visual e funcional do produto |

---

# Product Journey

```mermaid
flowchart TD
    Landing["Landing Page"]

    Landing --> Login["Login"]
    Landing --> Register["Owner Registration"]
    Landing --> Demonstration["Visual Demonstration"]

    Register --> BusinessCreation["Business Creation"]
    Login --> BusinessSelection["Business Selection"]

    BusinessCreation --> Dashboard["Staff Dashboard"]
    BusinessSelection --> Dashboard

    Demonstration --> PublicBusiness["Public Business Page"]
    PublicBusiness --> Booking["Public Booking"]
    Booking --> Cart["Appointment Cart"]
    Cart --> Checkout["Checkout"]
    Checkout --> Confirmation["Appointment Confirmation"]

    Dashboard --> Agenda["Agenda"]
    Dashboard --> Collaborators["Collaborators"]
    Dashboard --> Services["Services"]
    Dashboard --> Finance["Finance"]
    Dashboard --> Settings["Business Settings"]