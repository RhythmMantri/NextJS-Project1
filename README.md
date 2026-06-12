# Foodies  
  
A Next.js food recipe sharing platform where users can discover and share meals with a vibrant community. 
  
## Project Overview  
  
Foodies is a web application built with Next.js 14 that allows users to:  
- Browse a collection of delicious meals shared by the community  
- View detailed meal information including ingredients and instructions  
- Share their own favorite recipes with images  
- Connect with other food enthusiasts 
  
## Setup Instructions  
  
1. Install dependencies:  
\`\`\`bash  
npm install  
\`\`\`  
  
2. Initialize the database:  
\`\`\`bash  
node initdb.js  
\`\`\`  
  
3. Run the development server:  
\`\`\`bash  
npm run dev  
\`\`\`  
  
4. Open http://localhost:3000 in your browser. 
  
## Usage Guide  
  
- **Home Page** (/)` - Introduction and call-to-action for joining the community  
- **Meals** (/meals)` - Browse all available meals in a responsive grid  
- **Meal Details** (/meals/[slug])` - View individual meal details with instructions  
- **Share Meal** (/meals/share)` - Submit a new recipe with image upload  
- **Community** (/community)` - Learn about community benefits 
  
## Contribution Guidelines  
  
Contributions are welcome! Please ensure you follow the existing code style and patterns. 
  
---  
  
## Key Learnings  
  
This section documents evidence-based insights and takeaways from the project development process. 
  
### Technical Learnings  
  
#### 1. Next.js App Router Architecture  
The project demonstrates effective use of Next.js 14's App Router with file-based routing. Dynamic routes are implemented in app/meals/[mealSlug]/page.js for meal details, showing how the framework handles nested layouts and route segments. 
  
**Example:** The meal detail page uses generateMetadata for dynamic SEO optimization:  
  
\`\`\`javascript  
export async function generateMetadata({params}) {  
  const meal = getMeal(params.mealSlug);  
  if (!meal) {  
      notFound();  
  }  
  return {  
    title: meal.title,  
    description: meal.summary,  
  };  
}  
\`\`\` 
  
#### 2. Server Actions vs Client Components  
The project uses a hybrid approach with Server Actions ('use server' in lib/action.js) for form submissions and Client Components ('use client' in app/meals/share/page.js) for interactive UI. This demonstrates the importance of understanding when to use each pattern. 
  
**Key insight:** The shareMeal function in lib/action.js handles form validation and database operations server-side, while the form component manages client-side state with useFormState.  
  
#### 3. Image Optimization Strategy  
Static images are imported as modules in components/images/image-slideshow.js (e.g., import burgerImg from '@/assets/burger.jpg'), while user-uploaded images are stored in public/images/ and referenced by path. This separation provides optimal performance for both use cases. 
  
**Example:** The slideshow component pre-loads all images and cycles through them with CSS transitions, demonstrating efficient static asset handling.  
  
#### 4. Database Integration with better-sqlite3  
The project uses better-sqlite3 for synchronous database operations, which simplifies data access in server components. The database schema in initdb.js shows a clean, normalized structure for meal data. 
  
**Observation:** The synchronous nature of better-sqlite3 works well for small-scale applications but may require migration to async solutions (e.g., Prisma with PostgreSQL) for production-scale applications.  
  
#### 5. XSS Prevention Implementation  
The xss library is used in lib/meals.js to sanitize user-submitted instructions, demonstrating security-conscious development practices.  
  
\`\`\`javascript  
meal.instructions = xss(meal.instructions);  
\`\`\` 
### Process Learnings 
  
#### 1. Component Decomposition Benefits  
The project follows a clear component hierarchy:  
- Layout components (app/layout.js, components/main-header/)  
- Feature components (components/meals/, components/images/)  
- Page components (app/meals/page.js, app/community/page.js) 
  
This decomposition enables reusability (e.g., MealsGrid and MealItem are reused) and maintainability.  
  
#### 2. CSS Module Organization  
Each component has its own CSS module file (e.g., meal-item.module.css), preventing style conflicts and enabling component-scoped styling. This approach scales better than global CSS for larger applications. 
  
#### 3. Error Handling Patterns  
The project implements error boundaries at the route level (app/meals/error.js) and not-found pages (app/meals/not-found.js), demonstrating a layered error handling strategy. 
  
**Observation:** The error page could be improved with more specific error messages and recovery options.  
  
#### 4. File Structure Consistency  
The app/ directory follows Next.js conventions with:  
- Route-specific folders for pages  
- Nested dynamic routes ([mealSlug])  
- Parallel error and loading states  
- Shared layout components 
  
### Domain-Specific Insights  
  
#### 1. Food Recipe Data Model  
The meal schema captures essential recipe information:  
- Title, summary, and detailed instructions  
- Creator attribution with email contact  
- Image association for visual appeal  
- Unique slug for SEO-friendly URLs 
  
**Example:** The initdb.js file shows how recipe data is structured with clear, user-friendly fields.  
  
#### 2. Community Engagement Features  
The community page (app/community/page.js) emphasizes three key value propositions:  
- Recipe sharing and discovery  
- Social connection with like-minded people  
- Exclusive events participation 
  
This suggests that successful food platforms need both content and community features.  
  
#### 3. User-Generated Content Workflow  
The meal sharing flow demonstrates a complete UGC pipeline:  
1. Form input with client-side preview (image-picker.js)  
2. Server-side validation and sanitization  
3. File storage in public directory  
4. Database persistence  
5. Cache revalidation with revalidatePath 
  
### Recommendations for Future Similar Projects  
  
#### 1. Security Enhancements  
- Implement file type validation beyond extension checking in image-picker.js  
- Add file size limits to prevent storage abuse  
- Consider rate limiting for form submissions to prevent spam  
- Add CSRF protection for server actions 
  
#### 2. Performance Optimizations  
- Remove artificial delay in lib/meals.js (line 9: setTimeout) before production deployment  
- Implement image optimization for user-uploaded images using Next.js Image component  
- Add database connection pooling for better concurrent request handling  
- Consider caching strategies for frequently accessed meal data 
  
#### 3. Code Quality Improvements  
- Fix typo in app/not-found.js: NOt Found and Unfornu should be corrected  
- Fix typo in app/meals/error.js: Ocurred should be Occurred  
- Remove unused import in components/main-header/main-header.js: Children from React  
- Clean up unused files: app/meals/loading-out.js appears to be unused  
- Add proper error boundaries with recovery mechanisms 
  
#### 4. User Experience Enhancements  
- Add form validation feedback beyond the generic Invalid input message  
- Implement image preview in the share form for better user confidence  
- Add success confirmation after meal submission  
- Consider adding search/filter functionality for meal browsing 
  
#### 5. Testing and Documentation  
- Add unit tests for data layer functions (getMeals, getMeal, saveMeal)  
- Add integration tests for form submission flow  
- Document API endpoints and data models  
- Add TypeScript for better type safety and developer experience 
  
#### 6. Deployment Considerations  
- Database persistence: The SQLite database file (meals.db) should be properly managed in production  
- Environment variables: Move configuration to .env files  
- Image storage: Consider cloud storage (e.g., S3) for user-uploaded images  
- Static asset optimization: Ensure images are properly optimized for web delivery 
  
---  
  
## License  
  
This project is private and for educational purposes. 
