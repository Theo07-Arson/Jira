# Jira Clone - Task Management System

A modern, full-featured task management system built with Next.js, TypeScript, and Firebase. This project replicates core Jira functionality with a clean, responsive interface.

## 🚀 Features

### Authentication & User Management
- **Firebase Authentication** with email/password and Google OAuth
- **Role-based access control** (Admin, Team Member)
- **User profile management** with avatar support

### Project Management
- **Create, edit, and delete projects** with custom colors
- **Project overview** with progress tracking
- **Team member management** and project assignments

### Task Management
- **Comprehensive task fields**: title, description, status, priority, due date, assignee
- **File attachments** via Firebase Storage
- **Activity logging** for task updates
- **Drag-and-drop Kanban board** with @dnd-kit
- **Multiple view modes** (Kanban, List)

### Dashboard & Analytics
- **Task statistics** and progress overview
- **Project summaries** with completion percentages
- **Recent activity** and quick actions
- **Responsive design** for all screen sizes

### UI/UX Features
- **Modern, clean interface** with Tailwind CSS
- **Smooth animations** and transitions
- **Color-coded priorities** and status indicators
- **Responsive design** for desktop, tablet, and mobile
- **Dark mode support** (ready for implementation)

## 🛠️ Tech Stack

- **Frontend**: Next.js 14, TypeScript, Tailwind CSS
- **Backend**: Firebase (Auth, Firestore, Storage)
- **State Management**: React Context API
- **Drag & Drop**: @dnd-kit
- **Forms**: React Hook Form with Zod validation
- **Icons**: Lucide React
- **Animations**: Framer Motion (ready for implementation)

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd jira-clone
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up Firebase**
   - Create a new Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Enable Authentication (Email/Password and Google)
   - Create a Firestore database
   - Enable Firebase Storage
   - Copy your Firebase config

4. **Configure environment variables**
   ```bash
   cp .env.local.example .env.local
   ```
   
   Update `.env.local` with your Firebase configuration:
   ```env
   NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key_here
   NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
   NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
   NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project_id.appspot.com
   NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
   NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
   ```

5. **Run the development server**
```bash
npm run dev
   ```

6. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 🏗️ Project Structure

```
src/
├── app/                    # Next.js app router pages
│   ├── dashboard/         # Dashboard page
│   ├── projects/          # Projects pages
│   │   └── [id]/         # Project detail page
│   ├── team/             # Team management
│   ├── settings/         # User settings
│   ├── login/            # Authentication pages
│   └── signup/
├── components/            # Reusable UI components
│   ├── Auth/             # Authentication components
│   ├── Layout/           # Layout components
│   ├── Projects/         # Project-related components
│   └── Tasks/            # Task-related components
├── context/              # React Context providers
├── lib/                  # Utility functions and Firebase config
├── types/                # TypeScript type definitions
└── styles/               # Global styles
```

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## 🚀 Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy automatically

### Firebase Hosting
1. Install Firebase CLI: `npm install -g firebase-tools`
2. Login: `firebase login`
3. Initialize: `firebase init hosting`
4. Build: `npm run build`
5. Deploy: `firebase deploy`

## 📱 Responsive Design

The application is fully responsive and optimized for:
- **Desktop** (1024px+)
- **Tablet** (768px - 1023px)
- **Mobile** (320px - 767px)

## 🎨 Customization

### Colors and Themes
- Modify `tailwind.config.js` for custom color schemes
- Update CSS variables in `globals.css` for theme customization

### Adding New Features
- Follow the existing component structure
- Use TypeScript interfaces for type safety
- Implement proper error handling
- Add loading states for better UX

## 🔒 Security Features

- **Firebase Security Rules** for data protection
- **Input validation** with Zod schemas
- **XSS protection** with React's built-in sanitization
- **CSRF protection** via Firebase Auth

## 📊 Performance Optimizations

- **Code splitting** with Next.js dynamic imports
- **Image optimization** with Next.js Image component
- **Lazy loading** for better initial load times
- **Efficient state management** with React Context

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) for the amazing React framework
- [Firebase](https://firebase.google.com/) for backend services
- [Tailwind CSS](https://tailwindcss.com/) for styling
- [Lucide React](https://lucide.dev/) for beautiful icons
- [@dnd-kit](https://dndkit.com/) for drag and drop functionality

## 📞 Support

If you have any questions or need help, please:
1. Check the [Issues](https://github.com/your-repo/issues) page
2. Create a new issue with detailed description
3. Contact the development team

---

**Happy coding! 🚀**