# ImpactFlow - Community Needs & Volunteer Coordination Platform

ImpactFlow is a comprehensive platform built for the Google Solution Challenge that connects volunteers, NGOs, educators, and community members in real-time. It provides a robust ecosystem for managing community needs, volunteer coordination, and virtual class scheduling, powered by AI and real-time data integrations.

## Core Features

### Community Needs Discovery & Management
- Problem Discovery: Browse and search for community problems by location, urgency, and keywords.
- Social Media Integration: Automatically aggregate needs from platforms like Twitter, Facebook, Instagram, and YouTube.
- AI-Based Priority Scoring: Intelligent scoring system that ranks problems by urgency, social engagement, and impact.
- Manual Problem Reporting: User-friendly forms for community members to report local issues with detailed descriptions, locations, and urgency levels.
- Volunteer Matching: Connect skilled volunteers with specific needs based on availability and skills.

### AI Chatbot Assistant
- Groq API Integration: Powered by the Groq AI SDK for blazing-fast inference.
- Real-time Data Access: The chatbot retrieves and reasons over live community needs and volunteer data directly from the Supabase database.
- Interactive Assistance: Provides helpful, data-driven responses regarding active issues and community engagement to guide users efficiently.

### Unified Authentication & User Management
- Multi-Provider Login: Supports seamless, secure authentication via Google OAuth and manual username/password logins.
- Email Verification: Enforces email verification as a prerequisite for first-time login for new users to maintain platform security.
- Role-Based Access Control: Distinct interfaces and permissions for Admin, Faculty, Student, and Volunteer/NGO roles.

### Educational Class Scheduling & Management
- Two-Step Scheduling Workflow: Admins can define class details and timings before managing or auto-generating Zoom meeting links.
- Conflict Validation: Built-in checks prevent scheduling conflicts if a faculty member is already booked.
- Past Classes Management: Interfaces to view past class recordings via a video player modal and manage existing records.
- Student Enrollment: Streamlined student interface that filters out already enrolled classes to prevent redundant enrollment attempts.
- Faculty Dashboard: Simplified class request flows with intuitive date and time pickers.
- Data Export: Robust CSV export functionality for admins to capture critical class metadata such as topic names, trainers, dates, and timings.

## User Workflows

### For Volunteers
1. Sign Up: Create an account and verify your email.
2. Browse Needs: Visit the active needs portal to view community problems.
3. Filter & Search: Utilize location and skill-based filters to find relevant opportunities.
4. Respond: Connect with coordinators or individuals to offer assistance.
5. Track Progress: Monitor the status of the initiatives you are involved in.

### For Admins & Coordinators
1. Dashboard Access: View comprehensive metrics on community needs and volunteer activity.
2. Class Management: Schedule classes, manage Zoom links, and oversee faculty assignments.
3. Data Export: Export class and enrollment data for external reporting.
4. Volunteer Matching: Oversee the connection between reported needs and available volunteers.

### For Students
1. Enrollment: Browse available classes filtered to show only un-enrolled options.
2. Participation: Access Zoom links and class details for enrolled courses.
3. Review: View recordings of past classes.

## Getting Started

### Prerequisites
- Node.js 18+ installed
- Supabase account for backend database and authentication
- Groq API key for the AI Chatbot Assistant
- (Optional) Social media API keys for real-time scraping
- (Optional) Zoom API credentials for automated meeting link generation

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/Google-SolutionChallenge.git
cd Google-SolutionChallenge
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.local.example .env.local
```

Edit `.env.local` and add your required credentials:
```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
GROQ_API_KEY=your_groq_api_key
```

4. Run the development server:
```bash
npm run dev
```

5. Open http://localhost:3000 with your browser to see the application.

## Database Setup

### Supabase Setup

1. Create a new project at supabase.com
2. Set up your database schema using the following SQL commands in the SQL Editor:

```sql
-- Create core tables
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  email TEXT,
  name TEXT,
  role TEXT,
  location TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE needs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  description TEXT,
  location TEXT NOT NULL,
  urgency_level TEXT,
  tags TEXT[],
  ngo_id UUID REFERENCES profiles(id),
  source TEXT,
  source_url TEXT,
  priority_score INTEGER,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE volunteers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES profiles(id),
  skills TEXT[],
  availability TEXT,
  location TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE tasks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  need_id UUID REFERENCES needs(id),
  volunteer_id UUID REFERENCES volunteers(id),
  status TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Note: Additional tables for classes, enrollments, and faculty scheduling are required based on platform features.

-- Create indexes for performance
CREATE INDEX idx_needs_location ON needs(location);
CREATE INDEX idx_needs_urgency ON needs(urgency_level);
CREATE INDEX idx_needs_priority_score ON needs(priority_score DESC);

-- Row Level Security (RLS) Policies
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own profile" ON profiles FOR SELECT USING (auth.uid() = id);
CREATE POLICY "Users can update own profile" ON profiles FOR UPDATE USING (auth.uid() = id);
CREATE POLICY "Users can insert own profile" ON profiles FOR INSERT WITH CHECK (auth.uid() = id);
```

## Social Media Integration

The platform includes social media scraping capabilities to automatically discover community needs. 

To enable real-time social media scraping:
1. See SOCIAL_MEDIA_SETUP.md for detailed instructions.
2. Obtain API keys from Twitter, Facebook, Instagram, and/or YouTube.
3. Add API keys to your environment variables.
4. Update the scraper service with real API calls.

For demonstration purposes, the current implementation provides mock data when searching through the /discover route.

## Project Structure

```text
src/
├── app/
│   ├── api/            # API Routes (including AI Chatbot and generation routes)
│   ├── auth/           # Authentication pages (Login, Signup)
│   ├── dashboard/      # Admin and NGO dashboards
│   ├── discover/       # Social media discovery interface
│   ├── needs/          # Community needs listing and submission
│   ├── volunteers/     # Volunteer management
│   └── page.tsx        # Main landing page
├── components/         # Reusable UI components (Atoms, Molecules, Organisms)
├── lib/                # Shared utilities, database types, and Supabase client
└── services/           # Core business logic (Auth, Needs, Volunteers, Scraper)
```

## Technology Stack

- Framework: Next.js 16 with App Router
- UI Library: React 19
- Styling: Tailwind CSS 4
- Database & Backend: Supabase (PostgreSQL)
- Authentication: Supabase Auth
- AI SDK: Groq SDK
- Icons: Lucide React
- Language: TypeScript

## Deployment

The application is optimized for deployment on Vercel:

1. Push your code to a GitHub repository.
2. Import the project into Vercel.
3. Configure the environment variables (Supabase URL/Key, Groq API Key).
4. Deploy the application.

Alternative deployment platforms include Netlify, Railway, AWS Amplify, and Digital Ocean App Platform.

## Contributing

Contributions are welcome! Please follow these steps:
1. Fork the repository.
2. Create a feature branch.
3. Commit your changes with clear, descriptive messages.
4. Submit a pull request for review.

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Developed for the Google Solution Challenge.
- Powered by Supabase for scalable backend services and authentication.
- AI features accelerated by the Groq API.
- UI built with modern, responsive design principles.
