# Skylink-EMS

## **Overview**
This **Enterprise Management System** is a Java-based application designed to structure and manage an aviation-related ecosystem. It facilitates the organization of enterprises, user roles, and employee directories within different functional entities.

## **Project Structure**
The system follows a hierarchical approach, starting from a broad ecosystem and breaking down into specific enterprises, organizations, user credentials, employees, and roles.

## Structural Class Diagram (Skylink EMS)

This diagram illustrates the Ecosystem-Enterprise-Organization pattern, which is the core of this project’s scalability.

``` mermaid
classDiagram
    class EcoSystem {
        -ArrayList~Enterprise~ enterpriseList
        -Network network
        +createAndAddEnterprise(type)
    }

    class Enterprise {
        <<abstract>>
        -EnterpriseType type
        -OrganizationDirectory organizationDirectory
    }

    class Organization {
        <<abstract>>
        -String name
        -EmployeeDirectory employeeDirectory
        -UserAccountDirectory userAccountDirectory
    }

    class UserAccount {
        -String username
        -String password
        -Role role
        +authenticate(pwd)
    }

    class Role {
        <<interface>>
        +createWorkArea()
    }

    EcoSystem "1" *-- "many" Enterprise : aggregates
    Enterprise "1" *-- "1" OrganizationDirectory : contains
    OrganizationDirectory "1" *-- "many" Organization : manages
    Organization "1" *-- "1" UserAccountDirectory : identifies
    UserAccountDirectory "1" *-- "many" UserAccount : authenticates
    UserAccount "many" --> "1" Role : assigned
```

## RBAC Authentication Sequence:

``` mermaid
sequenceDiagram
    participant U as User
    participant UA as UserAccountDirectory
    participant R as Role
    participant S as WorkArea (GUI)

    U->>UA: Input Credentials (username, password)
    UA->>UA: validateUser(username, password)
    alt is Valid
        UA-->>U: return UserAccount object
        U->>R: getRole()
        R->>S: createWorkArea(Enterprise, UserAccount)
        S-->>U: Render Role-Specific Dashboard
    else is Invalid
        UA-->>U: Error: Unauthorized
    end
```

### **Key Components** 
- **Ecosystem & Enterprise Directory**: The root of the system, managing various enterprises.
- **Enterprises**: Includes Fleet, People, Finance, and Maintenance enterprises.
- **Organizations**: Subdivisions such as Boeing, Airbus, Payroll, and Repair organizations.
- **User Credentials & Employee Directory**: Secure authentication and employee management.
- **Roles & Permissions**: Defined roles such as Fleet Manager, HR, Payroll Admin, Aircraft Purchase Manager, and others.

## **Tech Stack**
- **Java** (Core logic)
- **Object-Oriented Design** 
- **Data Structures** HashMaps, Lists
- **Swing/JavaFX** 
- **MySQL/PostgreSQL** 

## **Features**
✅ Enterprise and organization hierarchy management  
✅ Role-based access control (RBAC)  
✅ Secure user authentication  
✅ Employee directory management  

## **Installation & Usage**
1. Clone the repository:  
   ```
   git clone https://github.com/your-username/enterprise-management-system.git
   ```
2. Open the project in your preferred Java IDE.  
3. Configure database connection.  
4. Run the application.

## **Future Enhancements**
- API integration for enterprise-wide communication.
- Advanced UI/UX improvements.
- Real-time data visualization.  
