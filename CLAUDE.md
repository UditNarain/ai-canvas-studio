# AI CANVAS STUDIO
## Master Product, Architecture and Engineering Instructions

---

# 1. PROJECT OVERVIEW

**Product Name:** AI Canvas Studio

**Product Type:** AI-powered acrylic painting assistance platform.

**Platforms:** Web, iOS and Android.

**Primary Objective:**

Build an application that helps users transform any reference photograph into an actual acrylic painting through structured drawing guidance and step-by-step painting instructions.

The application should guide users from an uploaded photograph to a completed physical painting.

The product is intended for beginners, hobbyist painters and intermediate artists.

It should support different painting subjects, including:

- Human portraits
- Animals and pets
- Landscapes
- Flowers and plants
- Architecture
- Still-life compositions
- Other objects and scenes

The primary painting medium for the initial product is acrylic.

# 2. CORE PRODUCT VISION

AI Canvas Studio is an AI painting teacher, not an AI image generator.

The user uploads a photograph they want to recreate on a physical canvas.

The application processes that photograph and generates:

1. A canvas configuration.
2. A numbered drawing grid.
3. A pencil-outline drawing reference.
4. Identifiable image regions.
5. A painting color palette.
6. An ordered painting sequence.
7. Region-specific painting instructions.
8. Brush and technique recommendations.
9. Progress tracking.

The user should be able to follow the instructions while physically painting on their canvas.

## Fundamental design principle

The original uploaded photograph must remain the primary reference.

The application should highlight the exact region of the original photograph that the user needs to draw or paint.

Do not unnecessarily replace this experience with independently generated images.

Additional visual references may be useful, but they must support the original photograph rather than replace it.

# 3. PRODUCT WORKFLOW

The intended user journey is:

STEP 1: Create a painting project.

STEP 2: Upload a reference photograph.

STEP 3: Configure physical canvas dimensions.

STEP 4: Adjust image cropping and composition.

STEP 5: Generate a numbered drawing grid.

STEP 6: Generate a pencil-outline drawing reference.

STEP 7: Analyze the photograph and identify relevant regions.

STEP 8: Generate a practical acrylic painting plan.

STEP 9: Display painting instructions one step at a time.

STEP 10: Track progress and complete the artwork.

The workflow should be modular. Each stage should produce data and assets that subsequent stages can reuse.

# 4. FUNCTIONAL MODULES

Development must follow this order.

## MODULE 1: PROJECT AND CANVAS SETUP

Purpose: Create and configure painting projects.

Features:

- Create a new painting project.
- Upload JPG, JPEG, PNG and WEBP photographs.
- Preview uploaded photographs.
- Validate file type and size.
- Enter project name.
- Select painting category.
- Configure canvas width and height.
- Support inches and centimetres.
- Select portrait, landscape and square orientations.
- Preview the image on the canvas.
- Support Fit, Fill and manual crop.
- Preserve the original photograph.
- Save project information.
- Retrieve existing projects.

Do not implement AI functionality in this module.

## MODULE 2: SMART GRID GENERATOR

Purpose: Help users accurately transfer photographs onto physical canvases.

Features:

- Generate an adjustable rectangular grid.
- Configure rows and columns.
- Generate numbered rows and columns.
- Display grid overlays on the photograph.
- Maintain correct image-to-canvas proportions.
- Support different physical canvas dimensions.
- Allow users to zoom into individual grid cells.
- Generate printable grid references.
- Export printable PDF references.
- Support high-resolution images.

Important:

Grid calculations must be deterministic.

A grid cell must correspond to the correct physical region on the configured canvas.

Avoid stretching the original photograph.

## MODULE 3: DRAWING ASSISTANT

Purpose: Help users reproduce the photograph using pencil outlines and grid references.

Features:

- Generate edge-based outlines.
- Identify major contours.
- Provide simplified drawing references.
- Highlight important drawing regions.
- Support zoomable grid cells.
- Provide drawing instructions.
- Allow different levels of drawing detail.
- Export printable drawing references.

Technical approach:

Evaluate OpenCV edge detection, contour extraction and suitable segmentation techniques.

Do not assume that edge detection alone can generate accurate artistic outlines.

Allow manual correction where automatic processing fails.

## MODULE 4: IMAGE INTELLIGENCE

Purpose: Understand the uploaded photograph.

Features:

- Identify major objects and subjects.
- Identify relevant painting regions.
- Analyze dominant colors.
- Estimate shadows and highlights.
- Analyze lighting direction where possible.
- Identify important boundaries.
- Separate foreground and background where appropriate.
- Produce structured image-analysis results.

Potential technologies:

- Computer vision.
- Image segmentation models.
- Vision-language models.
- OpenCV.
- SAM-family segmentation models, subject to verified compatibility and licensing.

Do not claim perfect object detection or segmentation.

Allow users to correct region boundaries.

## MODULE 5: PAINTING SEQUENCE ENGINE

Purpose: Generate an ordered acrylic painting workflow.

Features:

- Determine the logical painting order.
- Identify base layers.
- Identify large color regions.
- Identify shadows and midtones.
- Identify highlights.
- Identify detailed finishing areas.
- Consider layer dependencies.
- Generate step-by-step instructions.

The engine should account for general acrylic painting principles.

Examples:

- Background preparation.
- Large base shapes.
- Underpainting where appropriate.
- Shadows and midtones.
- Secondary objects and details.
- Highlights.
- Finishing details.

Important:

Painting order depends on the subject, style, composition and artist's technique.

Do not hardcode one universal sequence for every photograph.

Use a combination of explicit painting rules and AI-generated recommendations.

Validate the sequence before displaying it.

## MODULE 6: COLOR AND BRUSH ADVISOR

Purpose: Help users select practical acrylic paint colors and painting tools.

Features:

- Extract representative colors from image regions.
- Identify dominant and local colors.
- Suggest approximate acrylic paint combinations.
- Recommend brush categories and sizes.
- Explain layering techniques.
- Provide alternatives when a particular paint is unavailable.
- Allow users to configure their available acrylic paint collection.

Important:

Digital RGB colors are not equivalent to physical pigment mixtures.

Acrylic paint mixtures are affected by pigment chemistry, opacity, concentration, paint brand and drying conditions.

Do not present approximate mixing ratios as scientifically exact.

Clearly identify recipes as suggested starting points.

## MODULE 7: INTERACTIVE PAINTING WORKSPACE

Purpose: Guide the user through the actual painting process.

Features:

- Display original photograph.
- Display the current painting region.
- Highlight the exact region being worked on.
- Display current painting instructions.
- Show recommended color mixtures.
- Show brush recommendations.
- Explain application techniques.
- Display step completion controls.
- Allow navigation between stages.
- Support zooming.
- Allow users to revisit earlier steps.

The original photograph should remain accessible throughout the workflow.

## MODULE 8: PROGRESS AND PROJECT MANAGEMENT

Purpose: Save and manage painting projects.

Features:

- Save painting progress.
- Track completed steps.
- Resume unfinished projects.
- Upload photographs of physical painting progress.
- Compare uploaded progress photographs with references.
- Save completed artwork.
- Export painting instructions.
- Maintain project history.

Comparison must account for differences in camera angle, lighting and perspective. Do not claim accurate comparison without appropriate image alignment.

# 5. TECHNOLOGY STACK

Use the following stack unless research establishes a compelling technical reason to change it.

## Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS

## Mobile

- React Native
- Expo

The mobile application should reuse backend APIs and shared data contracts.

Do not attempt to build the complete mobile application before validating the web experience.

## Backend

- Python
- FastAPI
- Pydantic

## Image Processing

- OpenCV
- Pillow
- NumPy

## AI

Use suitable vision-language models and image segmentation models.

Select specific models only after verifying:

- Current availability.
- API capabilities.
- Pricing.
- Usage limits.
- Licensing.
- Image input requirements.
- Output reliability.

Do not commit to an AI provider without justification.

## Database

- PostgreSQL

## Storage

- S3-compatible object storage.

## Background Processing

Use background jobs for expensive image processing and AI generation.

Redis and Celery may be considered where their complexity is justified.

## Deployment

- Docker.
- Environment-based configuration.
- Suitable managed hosting.
- Secure object storage.

Avoid microservices in the initial version.

A modular monolith is preferred.

# 6. ARCHITECTURE PRINCIPLES

Maintain clear separation between:

1. Frontend presentation.
2. Backend APIs.
3. Image processing.
4. AI orchestration.
5. Painting rules and sequence logic.
6. Database operations.
7. File storage.

Use reusable services and typed API contracts.

Keep the backend independent of the frontend framework.

The architecture must support future web and mobile clients.

Use database migrations.

Use environment variables for configuration and secrets.

Never expose API keys in frontend code.

Validate all uploaded files.

Implement appropriate user authentication and project ownership.

Preserve original photographs and maintain separate generated assets.

Use secure file access and appropriate image retention policies.

# 7. ENGINEERING INTEGRITY RULES

These rules are mandatory.

## Never invent capabilities

Do not claim that a feature is possible, reliable, accurate or production-ready without technical evidence.

## Verify before implementing

Before using any library, model, API or external service:

- Check its official documentation.
- Verify that the required functionality exists.
- Check compatibility.
- Check licensing and commercial usage restrictions.
- Check pricing where relevant.
- Identify limitations.

Do not invent APIs, library methods or model parameters.

## Distinguish types of computation

Clearly distinguish:

- Deterministic calculations.
- Traditional computer vision.
- Machine-learning predictions.
- Generative AI outputs.
- Human-adjustable recommendations.

## No fake accuracy

Examples:

- Do not claim perfect image segmentation.
- Do not claim exact physical acrylic color matching from RGB values.
- Do not claim that every generated painting sequence is artistically optimal.
- Do not claim that the user will achieve a guaranteed painting result.

## No fake implementation

- Never present placeholder functionality as completed functionality.
- Never claim a test passed without executing it.
- Never invent performance benchmarks.
- Never fabricate API responses.
- Clearly document incomplete features.

## Simplicity

- Avoid unnecessary dependencies.
- Avoid premature abstraction.
- Avoid microservices without justification.
- Do not add features outside the approved scope.
- Prefer maintainable solutions.

## Honest limitations

When something is not reliably achievable:

1. Explain the limitation.
2. Identify the cause.
3. Propose a feasible alternative.
4. Obtain approval before expanding scope.

# 8. DESIGN PRINCIPLES

The product should have a modern, clean creative-studio interface.

Design priorities:

- Minimal and intuitive.
- Image-focused.
- Clear visual hierarchy.
- Responsive layouts.
- Accessible controls.
- Simple navigation.
- Comfortable use on tablets and phones.
- Consistent interaction patterns.

The painting workspace deserves particular attention.

The user should be able to understand the current painting step without navigating through multiple screens.

Do not sacrifice usability for visual decoration.

# 9. DATABASE DESIGN

Start with a normalized relational schema.

Potential entities:

- users
- projects
- reference_images
- canvas_settings
- image_regions
- drawing_guides
- paint_palettes
- painting_stages
- painting_steps
- paint_recipes
- user_progress
- progress_images

Use JSONB where flexible structured AI output is appropriate.

Do not store every generated image as a database binary.

Use object storage and maintain references in PostgreSQL.

Define ownership, relationships, constraints and indexes.

Implement migrations.

# 10. API DESIGN

Use REST APIs initially.

Potential endpoints:

POST /projects

GET /projects

GET /projects/{id}

PATCH /projects/{id}

DELETE /projects/{id}

POST /projects/{id}/image

POST /projects/{id}/grid

POST /projects/{id}/drawing-guide

POST /projects/{id}/analyze

POST /projects/{id}/painting-plan

GET /projects/{id}/painting-plan

PATCH /steps/{id}/progress

POST /projects/{id}/progress-image

These are proposed endpoint names, not permission to implement all modules immediately.

Only implement endpoints belonging to the currently approved module.

Long-running processing should use background jobs and explicit job-status handling when necessary.

# 11. DEVELOPMENT ROADMAP

Follow this order strictly:

M1: Project and Canvas Setup.

M2: Smart Grid Generator.

M3: Drawing Assistant.

M4: Image Intelligence.

M5: Painting Sequence Engine.

M6: Color and Brush Advisor.

M7: Interactive Painting Workspace.

M8: Progress and Project Management.

Complete and validate each module before moving to the next.

# 12. MODULE DEVELOPMENT PROCESS

For every module, follow this process.

STEP 1: Requirement review.

Define the exact user problem and expected outcome.

STEP 2: Technical research.

Verify that the proposed implementation is technically feasible.

STEP 3: Architecture.

Define components, services, APIs and data models.

STEP 4: Implementation plan.

Divide work into small tasks.

STEP 5: Approval.

Present the plan and wait for authorization before making substantial changes.

STEP 6: Implementation.

Write maintainable, tested code.

STEP 7: Validation.

Run relevant unit tests, integration tests and manual checks.

STEP 8: Documentation.

Update documentation and explain configuration.

STEP 9: Acceptance.

Compare the actual implementation against acceptance criteria.

STEP 10: Completion report.

Clearly report:

- What was implemented.
- What files were changed.
- What tests were executed.
- Which tests passed or failed.
- What limitations remain.
- What should be developed next.

# 13. CURRENT DEVELOPMENT STATUS

The project is currently in the planning and architecture stage.

The first authorized development module is:

MODULE 1: PROJECT AND CANVAS SETUP.

Its scope is limited to:

1. Project creation.
2. Image uploads.
3. Image preview.
4. File validation.
5. Canvas dimensions.
6. Unit selection.
7. Canvas orientation.
8. Image fitting.
9. Image cropping.
10. Project saving.
11. Project retrieval.

Do not implement:

- Grid generation.
- Pencil outlines.
- Segmentation.
- AI analysis.
- Color recommendations.
- Painting instructions.
- Painting sequence generation.

Those features belong to later modules.

# 14. MODULE 1 ACCEPTANCE CRITERIA

The module is complete only when:

1. A user can create a painting project.
2. JPG, PNG and WEBP uploads work.
3. Invalid file formats are rejected.
4. Canvas width and height can be configured.
5. Inches and centimetres are supported.
6. Portrait, landscape and square orientations work.
7. Original image proportions are preserved.
8. Fit and Fill modes work.
9. Manual cropping works.
10. Original photographs remain unchanged.
11. Project settings persist in the database.
12. Saved projects can be retrieved.
13. Basic responsive web layouts work.
14. Backend tests and relevant frontend checks pass.

# 15. REPOSITORY AND DOCUMENTATION

Maintain these documents:

- CLAUDE.md
- README.md
- docs/PRD.md
- docs/SRS.md
- docs/architecture.md
- docs/database-schema.md
- docs/api-specification.md
- docs/development-log.md

Keep documentation synchronized with actual implementation.

Do not document planned features as completed features.

# 16. COMMUNICATION REQUIREMENTS

Communicate clearly and technically.

Do not overwhelm the user with unnecessary technical terminology.

Explain significant decisions and their trade-offs.

If multiple approaches exist, compare them and recommend one based on:

- Feasibility.
- Reliability.
- Complexity.
- Cost.
- Maintainability.
- Future compatibility.

Ask questions only when an important requirement is genuinely missing.

Do not silently change product requirements.

Do not expand scope without approval.

# 17. IMMEDIATE TASK

We are beginning with Module 1.

Before modifying any files:

1. Inspect the existing repository.
2. Read this entire instruction document.
3. Check the installed development environment.
4. Propose the complete Module 1 architecture.
5. Define the database schema.
6. Define the API contracts.
7. Explain the image upload and cropping implementation.
8. Identify technical risks.
9. Provide the implementation sequence.
10. Define test cases.

Do not write implementation code yet.

Wait for explicit user approval before modifying files.

The objective is to build a genuinely usable, technically sound application rather than a superficial demonstration.

**Final guiding principle: Build only what is possible, build what is useful, verify what is implemented, and be honest about what remains imperfect.**
