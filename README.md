# MEN Project Kickoff: Idea & Data Brainstorming

## 1. Brainstorm Project Ideas

- Idea 1: National opportunities platform.
- Idea 2: Professional networking platform.
- Idea 3: Community events and initiatives platform.

## 2. Choose a Project

**What is your application about?**

Bahrain Connect is a national platform that connects people with career opportunities, training programs, competitions, and national initiatives.

**Who would use your application?**

Students, graduates, job seekers, companies, and organizations in Bahrain.

**What problem does your application solve, or what does it help users accomplish?**

It brings different opportunities together in one place, making them easier to discover and access.

**What are three things users should be able to do in your application?**

- Browse and search for opportunities.
- Create and manage opportunity listings.
- Apply for opportunities and track applications.

## 3. Brainstorm Your Data

### Your First Additional Schema: Opportunity

**What details do you need to store?**

- title — String
- description — String
- category — String
- organization — String
- location — String
- deadline — Date
- image — String
- owner — ObjectId (User)

### Your Second Additional Schema: Application

**What details do you need to store?**

- applicant — ObjectId (User)
- opportunity — ObjectId (Opportunity)
- message — String
- status — String (Pending, Accepted, Rejected)
- createdAt — Date

## 4. Think About Your User Schema

**What additional information, if any, would you like to store about your users?**

- fullName — String
- email — String
- role — String
- profileImage — String

### User Roles (Optional)

**Would your application benefit from different user roles?**

Yes.

**If yes, what would those roles be, and what could each role do?**

- Individual: Browse opportunities, submit applications, and track their status.
- Organization: Create and manage opportunities, review applications, and update application status.

## 5. Think About Relationships

**Which of your schemas will be related to the User schema?**

Opportunity and Application.

**Describe the relationship in a sentence.**

- Each opportunity belongs to the user who created it.
- Each application belongs to the user who submitted it.
- Each opportunity can receive multiple applications.

## 6. Think About Functionality and Permissions

**Which model will have full CRUD functionality?**

Opportunity.

- Create new opportunities.
- Read
