## Code Formatting Rules
| **Rule** | **Description** |
|----------|-----------------|
|Indentation|2 spaces per indentation level.|
|Line Length|Max 90 characters per line.|
|Blank Line|- Two blank lines before top-level declarations (e.g., classes, functions).<br> - One blank line between methods within classes or functions.<br> - One blank line at the end of each file.| 
|Semicolons|Always use semicolons.|
|Imports|Sort imports: 1) external, 2) absolute aliases, 3) relative.|

## Naming Conventions
**File Naming:**
- Use PascalCase for page/component files: HomePage.tsx, UserProfile.tsx.
- API routes: use camelCase and group in folders: /api/users/getUser.ts.

**Variable, Function, Class Naming:**
- Components & Pages: PascalCase → JobCard.tsx
- Variables / Constants: camelCase → jobId, jobDescription
- Functions / Methods: camelCase → handlePost(), handleDelete()

**Branch Naming:**
- Use kebab-case (e.g., feature/job-posting, bugfix/fix-user-api).

**Commit Messages:**
- Use full sentences for clarity (e.g., Add user authentication feature).

## TypeScript Best Practices
- Always type your props and return values:
```
interface JobInfo {
  id: string;
  title: string;
  category: string;
}

const applyJob = (job: JobInfo): void => { ... }
```

- Avoid `any`


If you must use it temporarily, add a // TODO: replace any comment.
```
const fetchJob = async (): Promise<any> => {
  // TODO: replace `any` with proper type
}
```

## Security & Best Practices

- Always sanitize inputs (use zod for validation).
- Use parameterized queries (Prisma does this automatically).
- Don’t expose sensitive fields (passwords, tokens).
- Use bcrypt for passwords.
- Use NextAuth.js or similar for authentication.

## Performance

- Use Prisma select to fetch only needed fields:
```
await prisma.user.findMany({
  select: { id: true, email: true } // no password!
})
```
- Use caching (e.g., React Query, Redis) for expensive queries.
- Use indexes in Prisma schema for frequently queried fields.