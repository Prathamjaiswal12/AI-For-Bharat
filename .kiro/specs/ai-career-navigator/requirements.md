# Requirements Document

## Introduction

The AI Skill Gap & Career Navigator for Bharat is an AI-powered career intelligence platform designed to help college students and fresh graduates, particularly from Tier-2 and Tier-3 institutions, identify skill gaps and improve their job readiness. The system analyzes uploaded resumes using AI, compares extracted skills against industry demand data, generates a Job Readiness Score, and creates personalized 90-day roadmaps to bridge employability gaps and provide accessible career guidance.

## Glossary

- **System**: The AI Skill Gap & Career Navigator platform
- **User**: A college student or fresh graduate seeking career guidance
- **Resume**: A document uploaded by the User containing their educational background, skills, and experience
- **Skill_Extractor**: The AI component that parses resumes and identifies skills
- **Job_Readiness_Score**: A numerical score (0-100) indicating how prepared a User is for their target job role
- **Industry_Demand_Data**: Current market data about in-demand skills for various job roles
- **Skill_Gap**: The difference between a User's current skills and the skills required for their target role
- **Roadmap**: A personalized 90-day plan with actionable steps to improve skills
- **Career_Guidance_Engine**: The component that generates recommendations and roadmaps

## Requirements

### Requirement 1: Resume Upload and Storage

**User Story:** As a user, I want to upload my resume to the platform, so that the system can analyze my skills and qualifications.

#### Acceptance Criteria

1. WHEN a user uploads a resume file, THE System SHALL accept PDF, DOCX, and TXT formats
2. WHEN a resume file exceeds 10MB, THE System SHALL reject the upload and display an error message
3. WHEN a resume is successfully uploaded, THE System SHALL store the file securely and return a unique identifier
4. WHEN a user uploads a resume, THE System SHALL validate that the file is not corrupted or empty
5. WHEN a resume upload fails, THE System SHALL provide a descriptive error message indicating the reason for failure

### Requirement 2: Resume Parsing and Skill Extraction

**User Story:** As a user, I want the system to automatically extract my skills from my resume, so that I don't have to manually enter them.

#### Acceptance Criteria

1. WHEN a resume is uploaded, THE Skill_Extractor SHALL parse the document and extract text content
2. WHEN text is extracted from a resume, THE Skill_Extractor SHALL identify technical skills, soft skills, and domain knowledge
3. WHEN skills are extracted, THE Skill_Extractor SHALL categorize them into predefined skill categories (e.g., programming languages, frameworks, tools, soft skills)
4. WHEN the resume contains education information, THE Skill_Extractor SHALL extract degree, institution, and graduation year
5. WHEN the resume contains work experience, THE Skill_Extractor SHALL extract job titles, companies, and duration
6. WHEN skill extraction is complete, THE System SHALL store the extracted data in a structured format
7. IF the resume format is unreadable or contains no extractable content, THEN THE System SHALL notify the user and request a different format

### Requirement 3: Industry Demand Data Integration

**User Story:** As a system administrator, I want the platform to maintain up-to-date industry demand data, so that skill gap analysis remains relevant and accurate.

#### Acceptance Criteria

1. THE System SHALL maintain a database of job roles with associated required skills
2. THE System SHALL store skill demand levels (high, medium, low) for each job role
3. WHEN industry data is updated, THE System SHALL timestamp the update for tracking freshness
4. THE System SHALL support querying skills by job role category (e.g., Software Engineer, Data Analyst, Product Manager)
5. THE System SHALL include skill proficiency levels (beginner, intermediate, advanced) in the demand data

### Requirement 4: Skill Gap Analysis

**User Story:** As a user, I want to see which skills I'm missing for my target job role, so that I know what to focus on learning.

#### Acceptance Criteria

1. WHEN a user selects a target job role, THE System SHALL retrieve the required skills for that role from Industry_Demand_Data
2. WHEN required skills are retrieved, THE System SHALL compare them against the user's extracted skills
3. WHEN comparing skills, THE System SHALL identify missing skills that the user does not possess
4. WHEN comparing skills, THE System SHALL identify partial matches where the user has related but not exact skills
5. WHEN skill gap analysis is complete, THE System SHALL categorize gaps as critical, important, or nice-to-have based on demand levels
6. WHEN skill gaps are identified, THE System SHALL present them in a clear, prioritized list

### Requirement 5: Job Readiness Score Calculation

**User Story:** As a user, I want to receive a Job Readiness Score, so that I can understand my overall preparedness for my target role.

#### Acceptance Criteria

1. WHEN skill gap analysis is complete, THE System SHALL calculate a Job_Readiness_Score between 0 and 100
2. WHEN calculating the score, THE System SHALL weight critical skills more heavily than nice-to-have skills
3. WHEN calculating the score, THE System SHALL consider the number of matching skills versus total required skills
4. WHEN calculating the score, THE System SHALL factor in skill proficiency levels if available
5. WHEN the Job_Readiness_Score is calculated, THE System SHALL provide a score breakdown showing contribution from different skill categories
6. WHEN the score is below 50, THE System SHALL classify readiness as "Needs Improvement"
7. WHEN the score is between 50 and 75, THE System SHALL classify readiness as "Moderate"
8. WHEN the score is above 75, THE System SHALL classify readiness as "Job Ready"

### Requirement 6: Personalized 90-Day Roadmap Generation

**User Story:** As a user, I want to receive a personalized 90-day learning roadmap, so that I have a clear plan to improve my skills and job readiness.

#### Acceptance Criteria

1. WHEN a Job_Readiness_Score is calculated, THE Career_Guidance_Engine SHALL generate a 90-day roadmap
2. WHEN generating the roadmap, THE Career_Guidance_Engine SHALL prioritize critical skill gaps first
3. WHEN generating the roadmap, THE Career_Guidance_Engine SHALL divide the 90 days into three 30-day phases
4. WHEN creating roadmap phases, THE Career_Guidance_Engine SHALL assign 2-4 skills per phase based on learning complexity
5. WHEN assigning skills to phases, THE Career_Guidance_Engine SHALL include specific learning resources (courses, tutorials, projects)
6. WHEN the roadmap includes a skill, THE Career_Guidance_Engine SHALL provide estimated time to learn (in hours)
7. WHEN the roadmap is complete, THE System SHALL present it in a visual timeline format
8. WHEN a roadmap is generated, THE System SHALL allow users to download it as a PDF

### Requirement 7: Career Guidance Recommendations

**User Story:** As a user, I want to receive career guidance recommendations, so that I can make informed decisions about my career path.

#### Acceptance Criteria

1. WHEN a user's skills are analyzed, THE Career_Guidance_Engine SHALL suggest 3-5 suitable job roles based on skill matches
2. WHEN suggesting job roles, THE Career_Guidance_Engine SHALL rank them by match percentage
3. WHEN a job role is suggested, THE System SHALL provide a brief description and typical career path
4. WHEN generating recommendations, THE Career_Guidance_Engine SHALL consider the user's educational background
5. WHEN a user has strong skills in a particular domain, THE System SHALL highlight emerging opportunities in that domain

### Requirement 8: User Profile and History Management

**User Story:** As a user, I want to save my analysis results and track my progress over time, so that I can see how I'm improving.

#### Acceptance Criteria

1. WHEN a user creates an account, THE System SHALL store their profile information securely
2. WHEN a user completes a skill analysis, THE System SHALL save the results to their profile
3. WHEN a user returns to the platform, THE System SHALL display their previous Job_Readiness_Score and analysis history
4. WHEN a user uploads a new resume, THE System SHALL allow comparison with previous analyses
5. WHEN viewing history, THE System SHALL display score trends over time in a graphical format
6. THE System SHALL allow users to update their target job role at any time

### Requirement 9: Data Privacy and Security

**User Story:** As a user, I want my personal information and resume data to be kept secure and private, so that I can trust the platform with my sensitive information.

#### Acceptance Criteria

1. WHEN a user uploads a resume, THE System SHALL encrypt the file during storage
2. WHEN storing user data, THE System SHALL comply with data protection regulations (GDPR, applicable Indian data laws)
3. THE System SHALL not share user data with third parties without explicit consent
4. WHEN a user requests data deletion, THE System SHALL permanently remove all associated data within 30 days
5. WHEN accessing user data, THE System SHALL require authentication and authorization
6. THE System SHALL log all access to sensitive user data for audit purposes

### Requirement 10: AI Model Performance and Accuracy

**User Story:** As a system administrator, I want the AI skill extraction to be accurate and reliable, so that users receive meaningful analysis results.

#### Acceptance Criteria

1. WHEN extracting skills from resumes, THE Skill_Extractor SHALL achieve at least 85% accuracy on standard resume formats
2. WHEN the AI model encounters ambiguous terms, THE Skill_Extractor SHALL use context to disambiguate skill names
3. WHEN skill extraction fails to identify any skills, THE System SHALL prompt the user to manually add skills
4. THE System SHALL continuously improve the AI model based on user feedback and corrections
5. WHEN the AI model is updated, THE System SHALL version the model and track performance metrics

### Requirement 11: Accessibility and Localization

**User Story:** As a user from a Tier-2 or Tier-3 institution, I want the platform to be accessible and available in my preferred language, so that I can use it effectively.

#### Acceptance Criteria

1. THE System SHALL provide a user interface in English and Hindi as minimum supported languages
2. WHEN a user selects a language preference, THE System SHALL display all interface text in that language
3. THE System SHALL support screen readers for visually impaired users
4. THE System SHALL be responsive and work on mobile devices, tablets, and desktops
5. WHEN displaying content, THE System SHALL use clear, simple language appropriate for the target audience
6. THE System SHALL provide tooltips and help text for complex features

### Requirement 12: Performance and Scalability

**User Story:** As a system administrator, I want the platform to handle multiple concurrent users efficiently, so that the service remains fast and reliable.

#### Acceptance Criteria

1. WHEN a resume is uploaded, THE System SHALL complete parsing and skill extraction within 30 seconds
2. WHEN calculating a Job_Readiness_Score, THE System SHALL return results within 5 seconds
3. WHEN generating a roadmap, THE System SHALL complete the process within 10 seconds
4. THE System SHALL support at least 1000 concurrent users without performance degradation
5. WHEN system load is high, THE System SHALL queue requests and provide estimated wait times
6. THE System SHALL maintain 99.5% uptime during business hours
