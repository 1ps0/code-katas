# Contributing to Code Kata Practice Tool

Thank you for your interest in contributing to the Code Kata Practice Tool! This project thrives on the collective wisdom of the programming community, and we welcome contributions that align with our philosophy of meditative, high-quality coding practice.

## Philosophy & Guidelines

### Our Mission
We curate exceptional programming implementations for meditative practice. Every contribution should serve the goal of helping experienced developers maintain and refine their craft through deliberate, mindful repetition.

### Quality Standards
- **Authoritative Sources**: Implementations should come from official documentation, respected textbooks, or recognized experts
- **Educational Value**: Focus on fundamental patterns that transfer across domains
- **Clean Code**: Well-formatted, idiomatic, and maintainable
- **Multi-Language Consistency**: Equivalent implementations across JavaScript, Python, and C

## Types of Contributions

### 🎯 **New Kata Submissions**
The most valuable contributions. Each kata should:
- Demonstrate a fundamental programming concept
- Include high-quality implementations in all three languages
- Provide clear educational value
- Fit within our progressive complexity model

### 🐛 **Bug Reports & Fixes**
- UI/UX issues
- Cross-browser compatibility problems
- Typing or timing accuracy issues
- Kata content corrections

### 💡 **Feature Enhancements**
- Accessibility improvements
- Performance optimizations
- New meditation/mindfulness features
- User experience refinements

### 📚 **Documentation**
- Kata descriptions and learning objectives
- Usage instructions and tutorials
- Code comments and explanations
- Translation to other languages

## Contribution Process

### 1. Before You Start

**For New Katas:**
1. Check [existing issues](../../issues) to avoid duplicates
2. Review our [kata library structure](#kata-structure) 
3. Ensure you can provide implementations in all three languages
4. Verify your sources meet our [quality standards](#quality-standards)

**For Bug Fixes:**
1. Search existing issues to see if it's already reported
2. Test the issue in multiple browsers if applicable
3. Prepare a minimal reproduction case

### 2. Development Setup

```bash
# Clone the repository
git clone https://github.com/username/code-katas.git
cd code-katas

# Start a local server (optional, for testing)
python -m http.server 8000
# Open http://localhost:8000/kata-tool.html

# Create a feature branch
git checkout -b feature/your-contribution
```

### 3. Making Changes

#### For New Katas
1. Add your kata to the `KATA_LIBRARY` object in `kata-tool.html`
2. Follow the [kata structure format](#kata-structure)
3. Test all three language implementations
4. Update this document if you're adding a new complexity level

#### For Bug Fixes
1. Create a minimal test case
2. Implement the fix
3. Test across different browsers/devices
4. Document any breaking changes

#### For Features
1. Discuss major changes in an issue first
2. Maintain the meditative, distraction-free aesthetic
3. Ensure accessibility standards are met
4. Add appropriate documentation

### 4. Testing Your Changes

**Manual Testing Checklist:**
- [ ] Kata loads correctly in all three languages
- [ ] Code displays properly with syntax highlighting
- [ ] Typing practice works smoothly
- [ ] Timer functions correctly
- [ ] Meditation notes feature works
- [ ] Keyboard shortcuts function as expected
- [ ] Mobile responsiveness maintained
- [ ] Works in Chrome, Firefox, Safari, Edge

**Kata Quality Checklist:**
- [ ] Code runs without errors
- [ ] Follows language-specific best practices
- [ ] Includes meaningful test cases or usage examples
- [ ] Appropriate complexity for its level
- [ ] Clear, educational comments where needed

### 5. Submitting Your Contribution

1. **Commit your changes** with clear, descriptive messages:
   ```bash
   git add .
   git commit -m "Add binary search kata with all three language implementations"
   ```

2. **Push to your fork:**
   ```bash
   git push origin feature/your-contribution
   ```

3. **Create a Pull Request** with:
   - Clear title describing the change
   - Detailed description of what was added/fixed
   - Screenshots for UI changes
   - Testing notes and browser compatibility
   - Links to source materials for new katas

## Kata Structure

### Required Format
```javascript
"kata-id": {
  name: "Human-Readable Name",
  category: "fundamentals|control_structures|algorithms|design_patterns|advanced",
  complexity: 1-5,
  description: "Brief educational context and learning objectives",
  estimated_time: "X-Y minutes",
  practice_elements: [
    "Key concept 1",
    "Key concept 2", 
    "Key concept 3"
  ],
  languages: {
    javascript: {
      reference_code: `// Clean, well-commented implementation
function example() {
    // Demonstrate best practices
    return "result";
}

// Include usage example
console.log(example());`
    },
    python: {
      reference_code: `# Clean, well-commented implementation
def example():
    """Docstring explaining the function."""
    # Demonstrate best practices
    return "result"

# Include usage example
print(example())`
    },
    c: {
      reference_code: `#include <stdio.h>

// Clean, well-commented implementation
int example() {
    // Demonstrate best practices
    return 0;
}

int main() {
    // Include usage example
    printf("%d\\n", example());
    return 0;
}`
    }
  }
}
```

### Kata ID Guidelines
- Use kebab-case (e.g., "binary-search", "factory-pattern")
- Be descriptive but concise
- Avoid version numbers or language-specific terms

### Complexity Levels
- **Level 1 (5-10 min)**: Basic syntax, simple operations
- **Level 2 (10-20 min)**: Control structures, basic data structures  
- **Level 3 (15-25 min)**: Classic algorithms, recursive solutions
- **Level 4 (20-30 min)**: Design patterns, architectural concepts
- **Level 5 (25-40 min)**: Advanced algorithms, complex implementations

## Quality Standards

### Code Implementation Standards

#### JavaScript
- Use modern ES6+ features appropriately
- Follow functional programming principles where beneficial
- Include proper error handling
- Use meaningful variable names
- Add JSDoc comments for complex functions

#### Python
- Follow PEP 8 style guidelines
- Use type hints where appropriate
- Include docstrings for all functions/classes
- Leverage Python's built-in data structures
- Demonstrate Pythonic idioms

#### C
- Follow standard C conventions
- Include proper memory management
- Use meaningful function and variable names
- Add header guards for multi-file examples
- Include error checking for system calls

### Educational Standards

#### Learning Objectives
Each kata should clearly demonstrate:
- A specific programming concept or pattern
- Best practices for the given language
- Common use cases and applications
- Potential pitfalls and how to avoid them

#### Source Credibility
Acceptable sources include:
- Official language documentation
- Widely-used computer science textbooks
- Peer-reviewed academic publications
- Implementations by recognized language experts
- Open source projects with strong reputations

#### Accessibility
- Use clear, descriptive variable names
- Include explanatory comments
- Provide context about when/why to use the pattern
- Consider different skill levels within the target complexity

## Review Process

### What We Look For
- **Correctness**: Does the code work as intended?
- **Quality**: Is it clean, readable, and well-structured?
- **Educational Value**: Does it teach something meaningful?
- **Consistency**: Does it match our style and format?
- **Completeness**: Are all three languages implemented?

### Timeline
- Initial review within 1 week
- Feedback and iteration as needed
- Merge when all criteria are met

### Feedback
We provide constructive feedback focused on:
- Code quality and best practices
- Educational effectiveness
- Consistency with existing content
- User experience considerations

## Community Guidelines

### Code of Conduct
- Be respectful and constructive in all interactions
- Focus on the code and ideas, not personal attributes
- Welcome newcomers and help them learn our standards
- Assume positive intent in feedback and discussions

### Communication
- Use GitHub issues for bugs and feature requests
- Create discussions for questions and ideas
- Be patient with review timelines
- Provide context and rationale for your suggestions

## Getting Help

### Questions About Contributing
- Check existing issues and discussions
- Create a new discussion for general questions
- Reach out to maintainers for specific guidance

### Technical Questions
- Review the [DESIGN.md](DESIGN.md) for architectural decisions
- Check browser developer tools for runtime issues
- Test in multiple environments before reporting bugs

### Kata Ideas
If you have ideas but need help with implementation:
- Create an issue with the "kata-idea" label
- Describe the concept and learning objectives
- Include reference sources if you have them
- Community members can help with implementation

## Recognition

Contributors are recognized in several ways:
- Listed in commit history and GitHub contributors
- Mentioned in release notes for significant contributions
- Kata attribution in code comments
- Priority support for future contributions

Thank you for helping make programming practice more mindful and effective for developers worldwide!

---

*"The way to get started is to quit talking and begin doing."* - Walt Disney

Let's build something beautiful together! 🚀