# Webflow MCP: Complete Prompt & Capability Reference

This document outlines everything you can do with the Webflow MCP through natural language prompts in Cursor. The Webflow MCP provides comprehensive access to Webflow's API, enabling AI-powered site management, content creation, and design workflows.

## 🌐 Site Management

### List & Discover Sites
```
"Show me all my Webflow sites"
"List all sites in my workspace"
"What sites do I have access to?"
"Give me an overview of my Webflow projects"
```

### Get Site Details
```
"Get details for site [site-id]"
"Show me information about my site called 'Portfolio'"
"What's the status of site [site-id]?"
"Tell me about the domains and settings for [site-name]"
```

### Publish Sites
```
"Publish site [site-id] to all domains"
"Publish my portfolio site to the live domain"
"Deploy site [site-id] to webflow subdomain only"
"Publish [site-name] to custom domains: example.com, www.example.com"
```

## 📚 CMS Collections Management

### List Collections
```
"Show me all collections in site [site-id]"
"List CMS collections for my portfolio site"
"What collections exist in [site-name]?"
"Give me an overview of all content types in site [site-id]"
```

### Get Collection Details
```
"Get details for collection [collection-id]"
"Show me the schema for my 'Blog Posts' collection"
"What fields are in collection [collection-id]?"
"Describe the structure of my Products collection"
```

### Create New Collections
```
"Create a new collection called 'Blog Posts' in site [site-id]"
"Add a CMS collection for 'Team Members' with slug 'team-member'"
"Set up a new 'Portfolio Projects' collection"
"Create a 'Testimonials' collection with singular name 'testimonial'"
```

## 🔧 Collection Fields Management

### Create Text Fields
```
"Add a 'Title' text field to collection [collection-id]"
"Create a required 'Description' rich text field"
"Add an optional 'Summary' plain text field with help text"
"Set up an 'Email' field for the team collection"
```

### Create Media Fields
```
"Add an 'Featured Image' field to the blog collection"
"Create a 'Gallery' multi-image field"
"Add a 'Video' field for portfolio projects"
"Set up a 'PDF Download' file field"
```

### Create Option Fields
```
"Add a 'Status' option field with choices: Draft, Published, Archived"
"Create a 'Category' field with options: Design, Development, Marketing"
"Set up a 'Priority' field with High, Medium, Low options"
"Add a 'Type' selection field with custom options"
```

### Create Reference Fields
```
"Add a 'Author' reference field linking to the Team collection"
"Create a 'Related Projects' multi-reference field"
"Set up a 'Category' reference to the Categories collection"
"Add a 'Client' reference field for portfolio items"
```

### Create Other Field Types
```
"Add a 'Publication Date' date field"
"Create a 'Featured' switch/toggle field"
"Set up a 'Phone Number' field for team members"
"Add a 'Website URL' link field"
"Create a 'Background Color' color field"
"Add a 'Price' number field for products"
```

### Update Fields
```
"Make the 'Title' field required in collection [collection-id]"
"Update the help text for field [field-id]"
"Change the display name of field [field-id] to 'Featured Article'"
"Make the 'Email' field optional"
```

## 📝 Content Management (CMS Items)

### List Items
```
"Show me all items in collection [collection-id]"
"List all blog posts"
"Get the first 10 items from my portfolio collection"
"Show me published items only from [collection-name]"
"List items sorted by publication date"
```

### Create Items
```
"Create a new blog post with title 'Getting Started with Webflow'"
"Add a team member: John Doe, john@example.com, Designer"
"Create a portfolio item for my latest project"
"Add a new product: iPhone Case, $29.99, Electronics category"
```

### Create Items with Full Details
```
"Create a blog post with:
- Title: 'Advanced Webflow Techniques'
- Slug: 'advanced-webflow-techniques'
- Content: [detailed HTML content]
- Featured: true
- Category: Development
- Author: [author-reference-id]"
```

### Update Items
```
"Update item [item-id] to change the title to 'New Title'"
"Edit the blog post [item-id] to mark it as featured"
"Update team member [item-id] with new bio and profile picture"
"Change the status of item [item-id] to 'Published'"
```

### Publish Items
```
"Publish items [item-id-1, item-id-2] in collection [collection-id]"
"Make draft items live in the blog collection"
"Publish all pending blog posts"
"Go live with the latest portfolio updates"
```

### Delete Items
```
"Delete item [item-id] from collection [collection-id]"
"Remove the blog post about outdated techniques"
"Delete all archived items from the news collection"
"Remove item [item-id] from all locales"
```

## 🎨 Components Management

### List Components
```
"Show me all components in site [site-id]"
"List available components for my design system"
"What reusable components do I have?"
"Display all component versions in site [site-id]"
```

### Get Component Content
```
"Show me the content structure of component [component-id]"
"Get the text and elements in my header component"
"Display the component content for [component-name]"
"What's inside component [component-id]?"
```

### Update Component Content
```
"Update component [component-id] to change the heading text to 'Welcome'"
"Modify the button text in component [component-id] to 'Get Started'"
"Update the hero component with new copy and call-to-action"
"Change the testimonial component quote and author name"
```

### Manage Component Properties
```
"Show me the properties of component [component-id]"
"What customizable properties does my button component have?"
"Update component [component-id] property 'buttonText' to 'Learn More'"
"Set the 'backgroundColor' property to '#FF5733' for component [component-id]"
```

## 📄 Page Management

### List Pages
```
"Show me all pages in site [site-id]"
"List all pages in my website"
"What pages exist in my site?"
"Display page hierarchy for site [site-id]"
```

### Get Page Information
```
"Get metadata for page [page-id]"
"Show me SEO settings for the homepage"
"What's the title and description of page [page-id]?"
"Display Open Graph settings for my about page"
```

### Update Page Settings
```
"Update page [page-id] title to 'About Our Company'"
"Change the SEO description for page [page-id]"
"Set the page slug to 'about-us' for page [page-id]"
"Update Open Graph title and description for the homepage"
"Mark page [page-id] as draft"
"Publish page [page-id]"
```

### Get Page Content
```
"Show me the content structure of page [page-id]"
"Get all elements and text from the homepage"
"Display the page content for [page-name]"
"What components are used on page [page-id]?"
```

### Update Page Content
```
"Update the headline on page [page-id] to 'Welcome to Our Site'"
"Change the hero text on the homepage"
"Update contact information on the contact page"
"Modify the call-to-action button text on page [page-id]"
```

## 🔧 Scripts Management

### List Scripts
```
"Show me all registered scripts for site [site-id]"
"List all applied scripts on my website"
"What custom scripts are running on site [site-id]?"
"Display all tracking and analytics scripts"
```

### Add Scripts
```
"Add Google Analytics script to site [site-id]"
"Register a new inline script for custom tracking"
"Add a script to the header with custom JavaScript code"
"Insert Facebook Pixel script into the site footer"
```

### Remove Scripts
```
"Delete all scripts from site [site-id]"
"Remove script [script-id] from my website"
"Clean up all custom scripts"
"Remove tracking scripts from site [site-id]"
```

## 🤖 AI-Powered Assistance

### Ask Webflow AI
```
"Ask Webflow AI: How do I set up e-commerce in Webflow?"
"Get help from Webflow AI about responsive design best practices"
"Ask Webflow AI about SEO optimization for my site"
"Help me understand Webflow CMS limitations and workarounds"
"Ask Webflow AI about integrating third-party services"
```

## 🎯 Advanced Workflows & Combinations

### Complete Site Setup
```
"Set up a complete blog for site [site-id] with:
- Blog Posts collection (title, content, author, date, featured image)
- Categories collection
- Authors collection
- Create 5 sample blog posts
- Set up proper references between collections"
```

### Content Migration
```
"Help me migrate content from my old CMS:
- Create matching collections based on this structure: [paste structure]
- Import these items: [paste data]
- Set up proper relationships and references"
```

### Design System Implementation
```
"Create a design system for site [site-id]:
- Set up color palette components
- Create typography components
- Build button component variations
- Set up spacing and layout components"
```

### E-commerce Setup
```
"Set up an e-commerce structure:
- Products collection with all necessary fields
- Categories and subcategories
- Inventory tracking fields
- Product variants and options"
```

### Multi-language Site Management
```
"Help me manage multi-language content:
- Show me all locales for site [site-id]
- Update content for specific locales
- Translate component text for different languages"
```

### Bulk Operations
```
"Perform bulk operations:
- Update all blog posts to mark them as reviewed
- Change category for all items tagged 'old-category'
- Publish all draft items in collection [collection-id]
- Update publication dates for all archived content"
```

### SEO & Performance
```
"Optimize my site for SEO:
- Update all page titles and descriptions
- Check for missing alt texts on images
- Ensure all pages have proper meta tags
- Review and update Open Graph settings"
```

### Analytics & Tracking Setup
```
"Set up comprehensive tracking:
- Add Google Analytics 4
- Install Facebook Pixel
- Set up conversion tracking
- Add custom event tracking scripts"
```

## 🔍 Data Analysis & Reporting

### Content Audits
```
"Audit my content:
- List all collections and their item counts
- Find collections with empty or incomplete items
- Show me pages that need content updates
- Identify unused components"
```

### Site Health Checks
```
"Check my site health:
- List all unpublished changes
- Show me broken references between collections
- Find pages with missing SEO data
- Identify components that need updates"
```

### Performance Reviews
```
"Review site performance:
- List all custom scripts and their purposes
- Show me image optimization opportunities
- Identify large content that might slow loading
- Check for duplicate or unnecessary components"
```

## 💡 Tips for Effective Prompts

### Be Specific
- Use exact site IDs, collection IDs, or names when possible
- Specify the type of field or content you want to create
- Include all required information in your initial prompt

### Provide Context
- Mention the purpose or goal of what you're building
- Describe the type of website or business
- Explain relationships between different content types

### Use Natural Language
- Write prompts as if talking to a colleague
- Ask follow-up questions to clarify or expand on results
- Request explanations of any actions taken

### Combine Operations
- Request multiple related actions in a single prompt
- Ask for complete workflows rather than individual steps
- Specify the order of operations when sequence matters

## 🚨 Important Notes

### Permissions
- Ensure your Webflow API token has proper permissions
- Some operations require site owner or admin access
- Publishing actions affect live websites

### Rate Limits
- Webflow API has rate limits that may affect bulk operations
- Large operations might take time to complete
- Consider breaking large requests into smaller batches

### Data Safety
- Always backup important content before bulk operations
- Test changes on staging sites when possible
- Verify results before publishing to live sites

### Best Practices
- Use descriptive names for collections and fields
- Follow consistent naming conventions
- Document custom fields and their purposes
- Keep content organized with proper categorization

This comprehensive guide covers all available Webflow MCP capabilities. Use these prompts as starting points and adapt them to your specific needs and workflows.
