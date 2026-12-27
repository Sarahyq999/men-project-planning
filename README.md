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

- Create: Add new opportunities.
- Read: View available opportunities.
- Update: Edit existing opportunities.
- Delete: Remove opportunities.

The Application model will allow users to submit and view applications, while organizations can update their status.

**What actions should require a user to be signed in?**

- Creating opportunities.
- Editing and deleting their own opportunities.
- Submitting applications.
- Viewing personal applications.
- Reviewing and updating applications for their own opportunities.

Visitors can browse opportunities without signing in. Protected routes will use the `isSignedIn` middleware.

## 7. Choose a Visual Theme

**Which style would suit your application?**

I haven't decided on the visual theme yet.

**What colors would you like to use?**

I haven't decided on the colors yet.

**Are there any websites or applications that inspire you?**

I am still exploring different websites and design ideas.

## 8. Explore Stretch Goals

**Are there any additional features or APIs you would be interested in exploring?**

- Advanced search and filtering.
- Opportunity calendar.
- Email notifications.
- Image upload.
- Future expansion across GCC countries.

**How would these features benefit your application's users?**

They would help users find opportunities, stay updated, and manage their applications more easily.

## 9. Start Thinking About User Stories

1. **Create:** As an organization, I want to create an opportunity listing so that users can apply for it.

2. **Read:** As a user, I want to view available opportunities so that I can find suitable ones.

3. **Update:** As an organization, I want to edit or update the opportunities I created so that the information stays accurate.

4. **Delete:** As an organization, I want to delete my opportunity listings so that unavailable opportunities are removed.

5. **Apply:** As a user, I want to apply for available opportunities so that I can participate.

6. **Application Status:** As a user, I want to check the status of my applications so that I can follow my progress.

7. **Search:** As a user, I want to search and filter opportunities so that I can find relevant ones.

8. **Vision and Mission:** As a user, I want to read about the platform's vision and mission so that I can understand its purpose.

9. **Authentication:** As a user, I want to sign up and sign in so that I can access my account.
