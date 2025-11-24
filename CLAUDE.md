# CLAUDE.md - AI Assistant Guide for hello-world Repository

## Project Overview

This is a beginner-friendly GitHub Pages website repository designed as a learning tool for new GitHub users. The project demonstrates basic web development concepts and GitHub workflows through a simple static website.

**Repository**: Xaicus/hello-world
**Type**: Static Website (GitHub Pages)
**Tech Stack**: HTML, CSS
**Purpose**: Educational - First GitHub repository and website tutorial

## Repository Structure

```
hello-world/
├── index.html           # Main website page
├── styles.css           # CSS styling for the website
├── README.md            # User-facing documentation and tutorial
├── CLAUDE.md            # AI assistant guide (this file)
└── images/              # Image assets
    └── create-octocat.png
```

## File Descriptions

### index.html
- **Purpose**: Main HTML page for the GitHub Pages website
- **Current State**: Default template with placeholder content
- **Key Elements**:
  - Line 12: Octocat GIF image from GitHub's Octodex
  - Line 15: Welcome message (intended to be customized by users)
- **Styling**: Linked to `styles.css` (line 7)

### styles.css
- **Purpose**: CSS stylesheet for visual presentation
- **Key Styles**:
  - Global reset (margins/padding)
  - Octocat image: 384px width, centered with 50px margin
  - Text: Monaco monospace font, 30px, centered, 400px width
- **Design Philosophy**: Minimal, centered layout with monospace aesthetic

### README.md
- **Purpose**: Tutorial documentation for learning GitHub
- **Target Audience**: First-time GitHub users
- **Content**: Step-by-step guide covering:
  - Repository basics
  - GitHub Pages setup
  - Making commits
  - Editing files through GitHub interface
- **Note**: This is educational content, not typical project documentation

### images/
- **Contents**: create-octocat.png (270KB)
- **Purpose**: Asset storage for website images
- **Usage**: Referenced in README.md for documentation

## Development Workflows

### Making Changes to the Website

1. **Edit Content**:
   - Modify `index.html` for structural/content changes
   - Modify `styles.css` for visual styling changes

2. **Test Locally** (if applicable):
   - Simply open `index.html` in a web browser
   - No build process or local server required

3. **Commit Changes**:
   - Use clear, descriptive commit messages
   - Example: "Update welcome message with user introduction"
   - Follow the pattern: verb + what was changed + why (if not obvious)

4. **Push to Branch**:
   - Always develop on feature branches starting with `claude/`
   - Push to origin using: `git push -u origin <branch-name>`
   - Branch names must end with session ID for authentication

### GitHub Pages Publishing

- **Deployment**: Automatic upon push to the default branch
- **URL Pattern**: `https://username.github.io/repository-name/`
- **Delay**: Changes may take a few minutes to appear live

## Key Conventions

### HTML Conventions
- Use proper HTML5 structure
- Include appropriate meta tags (charset, title)
- Keep inline comments for instructional purposes (see line 14)
- Maintain semantic HTML structure

### CSS Conventions
- Use ID selectors for unique elements (`#octocat`)
- Use element selectors for global styles (`p`, `*`)
- Keep styles minimal and focused
- Use standard CSS (no preprocessors)

### Git Conventions
- **Branch Naming**: Feature branches must start with `claude/` and end with session ID
- **Commit Messages**: Imperative mood, clear and concise
- **No Force Push**: Avoid force pushing, especially to main/master
- **Clean History**: One logical change per commit

## AI Assistant Guidelines

### When Working on This Repository

1. **Understand the Educational Context**:
   - This is a learning tool for GitHub beginners
   - Changes should remain simple and accessible
   - Preserve the tutorial nature of README.md

2. **Keep It Simple**:
   - Don't over-engineer solutions
   - Avoid introducing unnecessary complexity (frameworks, build tools, etc.)
   - This is intentionally a minimal static site

3. **Preserve Learning Materials**:
   - README.md is instructional content - don't treat it as typical docs
   - Comments in HTML are for learning purposes
   - Maintain the beginner-friendly nature

4. **Making Changes**:
   - Always read files before modifying them
   - Test changes logically (HTML/CSS are straightforward)
   - Keep the visual simplicity and centered design aesthetic
   - Don't add features unless explicitly requested

5. **Common Tasks**:
   - **Update Welcome Message**: Edit line 15 in index.html
   - **Change Octocat Image**: Modify img src on line 12
   - **Adjust Styling**: Modify styles.css (test that centering is maintained)
   - **Add Content**: Keep it simple, maintain the existing structure

6. **What NOT to Do**:
   - Don't add JavaScript unless explicitly requested
   - Don't introduce build systems (webpack, npm, etc.)
   - Don't add frameworks (React, Vue, etc.)
   - Don't create additional pages without good reason
   - Don't remove or significantly alter README.md without permission

### Code Style Preferences

**HTML**:
- 2-space indentation
- Lowercase tag names
- Double quotes for attributes
- Self-closing tags for images

**CSS**:
- No space before opening brace
- Properties in logical order (display, dimensions, spacing, typography)
- Semicolons after every property
- Readable property names

### Testing Checklist

Before committing changes to HTML/CSS:
- [ ] Visual layout remains centered and clean
- [ ] Text is readable with adequate spacing
- [ ] Images display correctly
- [ ] No broken links or missing resources
- [ ] HTML validates (proper nesting, closed tags)
- [ ] CSS syntax is correct (no missing semicolons/braces)

### Git Branch Strategy

**Current Branch**: `claude/claude-md-micvwuvwtmlkuces-01EZaP6VwRakUZzZShjEixne`

- All development must occur on this branch
- Commit frequently with clear messages
- Push when changes are complete and tested
- Use format: `git push -u origin <branch-name>`

### Common Pitfalls to Avoid

1. **Over-complication**: This is a simple static site - keep it that way
2. **Breaking the tutorial**: README.md is learning material, not project docs
3. **Styling issues**: Test that centered layout is maintained
4. **Git operations**: Always use proper branch, never push to main without permission
5. **Accessibility**: Keep the site accessible (alt text, semantic HTML)

## Project History

- **Initial Commit** (e194beb): Repository setup with default GitHub Pages template

## Additional Resources

- [GitHub Pages Documentation](https://pages.github.com/)
- [HTML5 Specification](https://html.spec.whatwg.org/)
- [CSS Documentation](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [GitHub Guides](https://guides.github.com/)

## Questions to Ask Before Making Changes

1. Does this change align with the educational/beginner-friendly nature of the project?
2. Will this increase complexity unnecessarily?
3. Have I read and understood the existing code?
4. Are there existing patterns I should follow?
5. Is this change explicitly requested or clearly necessary?

---

**Last Updated**: 2025-11-24
**Maintained by**: AI assistants working with repository owner
**Purpose**: Guide AI assistants in understanding and maintaining this repository effectively
