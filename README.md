# WhimsyWeave - JTZOUH4

<p align="center">
  <a href="https://github.com/your-org/whimsyweave/commits/main">
    <img alt="GitHub last commit" src="https://img.shields.io/github/last-commit/your-org/whimsyweave/main?style=flat-square">
  </a>
  <a href="https://github.com/your-org/whimsyweave/stargazers">
    <img alt="GitHub stars" src="https://img.shields.io/github/stars/your-org/whimsyweave?style=flat-square&color=yellow">
  </a>
  <a href="https://github.com/your-org/whimsyweave/issues">
    <img alt="GitHub issues" src="https://img.shields.io/github/issues/your-org/whimsyweave?style=flat-square">
  </a>
  <a href="https://www.ruby-lang.org/en/downloads/">
    <img alt="Ruby version" src="https://img.shields.io/badge/ruby-3.2.2-brightgreen.svg?style=flat-square">
  </a>
  <a href="https://rubyonrails.org/">
    <img alt="Rails version" src="https://img.shields.io/badge/rails-7.1.3.2-blue.svg?style=flat-square">
  </a>
  <img alt="License" src="https://img.shields.io/github/license/your-org/whimsyweave?style=flat-square">
</p>

## ✨ About the Project

Welcome to **WhimsyWeave - JTZOUH4**! 🎉

WhimsyWeave is more than just a platform; it's a vibrant digital loom where creativity, collaboration, and community intertwine. Our vision is to empower individuals and small businesses to craft, showcase, and share their unique digital creations with the world, fostering a supportive ecosystem of makers and admirers. The 'JTZOUH4' designation refers to our internal project code: "Journey Towards Zero-friction Online User Hub, Phase 4," signifying a crucial developmental milestone focused on unparalleled user experience and robust community features.

In an increasingly digital world, creators often struggle to find a centralized, intuitive, and secure space to present their work, connect with like-minded individuals, and even monetize their passions without the complexities of building their own dedicated websites. WhimsyWeave steps in to bridge this gap, offering a beautifully designed, highly customizable, and feature-rich platform that simplifies the entire creative journey.

Whether you're an artist looking to display your portfolio, a writer seeking a space for your stories, a developer wanting to share open-source tools, or a small business aiming to launch an online storefront for unique digital products, WhimsyWeave provides the tools you need to succeed. We believe that every creation, no matter how whimsical or intricate, deserves a professional and engaging showcase.

Our core mission is to:
*   **Empower Creators:** Provide intuitive tools for content creation, organization, and presentation.
*   **Foster Community:** Build a supportive network where creators can connect, collaborate, and grow.
*   **Simplify Engagement:** Offer seamless ways for audiences to discover, interact with, and support their favorite creators.
*   **Ensure Security & Reliability:** Maintain a robust, secure, and scalable platform that creators can trust.

WhimsyWeave is built on the solid foundation of Ruby on Rails, celebrated for its developer-friendly conventions, robust ecosystem, and incredible productivity. This choice allows us to rapidly iterate on features while maintaining high code quality and performance, ensuring a smooth experience for both developers and end-users.

Join us in weaving the future of digital creativity!

## 🌟 Key Features

WhimsyWeave is packed with functionalities designed to make the creative journey delightful and efficient. Here's a glimpse of what makes it special:

### User Experience & Core Functionality
*   **Intuitive User Dashboards:** Personalized dashboards for each user, providing quick access to their projects, analytics, messages, and settings.
*   **Comprehensive User Authentication:** Secure sign-up, login, password reset, and social media authentication (OAuth) for seamless access.
*   **Profile Customization:** Users can personalize their public profiles with bios, social links, profile pictures, and banner images to truly reflect their brand.
*   **Responsive Design:** A beautiful and functional interface that adapts flawlessly across all devices, from desktops to mobile phones.

### Content Creation & Management
*   **Dynamic Project Portfolios:** Create and manage diverse project types (e.g., art galleries, writing portfolios, code showcases, digital product listings) with rich media support.
*   **Rich Text Editor (WYSIWYG):** An intuitive editor for crafting engaging descriptions, blog posts, and project details with formatting, image embeds, and link support.
*   **Drag-and-Drop Media Uploads:** Effortlessly upload images, videos, audio files, and other digital assets using Active Storage.
*   **Categorization & Tagging:** Organize content with custom categories and tags for improved discoverability and user navigation.
*   **Versioning & Drafts:** Ability to save drafts and potentially manage different versions of content before publishing.

### Community & Engagement
*   **Follow System:** Users can follow their favorite creators to receive updates and new content notifications.
*   **Commenting & Likes:** Interactive features allowing users to comment on projects and express appreciation.
*   **Direct Messaging:** A secure internal messaging system for direct communication between users.
*   **Activity Feeds:** Personalized feeds showcasing new projects, comments, and interactions from followed creators.
*   **Public & Private Projects:** Control visibility of projects, allowing users to share broadly or keep some content private.

### Monetization & Support (Future Roadmap)
*   **Subscription Tiers:** Ability for creators to offer premium content or access through subscription models.
*   **Tip Jar/Donations:** A simple way for fans to directly support their favorite creators.
*   **Digital Product Sales:** Integrated e-commerce functionality for selling digital goods (e.g., e-books, templates, presets).
*   **Affiliate Programs:** Potential integration for creators to earn through affiliate partnerships.

### Performance & Security
*   **Optimized Performance:** Efficient database queries, caching strategies (Redis), and background job processing (Sidekiq) to ensure a fast and smooth experience.
*   **Robust Security:** Implemented best practices against common web vulnerabilities (CSRF, XSS, SQL Injection), secure password hashing, and role-based access control.
*   **Comprehensive Search:** Powerful search functionality across projects, users, and tags using solutions like PostgreSQL's full-text search or Elasticsearch.

### Administration
*   **Admin Dashboard:** A dedicated interface for site administrators to manage users, content, settings, and monitor site activity.
*   **Content Moderation Tools:** Capabilities for reviewing and moderating user-generated content to maintain a safe and respectful community.
*   **Analytics & Reporting:** Basic insights into site usage, popular content, and user engagement.

These features form the backbone of WhimsyWeave, designed to create a rich, interactive, and supportive environment for the digital creative community.

## 🚀 Installation

Follow these steps to get WhimsyWeave up and running on your local machine.

### Prerequisites

Before you begin, ensure you have the following installed:

*   **Ruby:** Version `3.2.2` (or newer). We recommend using `rbenv` or `RVM` for managing Ruby versions.
    ```bash
    # Check Ruby version
    ruby -v
    ```
*   **Ruby on Rails:** Version `7.1.3.2` (or newer).
    ```bash
    # Check Rails version
    rails -v
    ```
*   **PostgreSQL:** Version `14` or newer. This is our preferred database.
    ```bash
    # Check PostgreSQL version
    psql --version
    ```
    Ensure your PostgreSQL server is running and you have a user with appropriate permissions.
*   **Node.js:** Version `18.x` or newer.
    ```bash
    # Check Node.js version
    node -v
    ```
*   **Yarn:** Version `1.x` or newer (used for JavaScript package management).
    ```bash
    # Check Yarn version
    yarn -v
    ```
*   **Git:** For cloning the repository.
    ```bash
    # Check Git version
    git --version
    ```
*   **ImageMagick:** Required for image processing via Active Storage.
    ```bash
    # Check ImageMagick version (might be `convert -v` or `magick -v` depending on OS)
    convert -v
    ```
    *   **macOS (Homebrew):** `brew install imagemagick`
    *   **Ubuntu/Debian:** `sudo apt-get install imagemagick`
    *   **CentOS/Fedora:** `sudo yum install ImageMagick`

### Step-by-Step Setup

1.  **Clone the Repository:**
    First, clone the WhimsyWeave repository to your local machine:
    ```bash
    git clone https://github.com/your-org/whimsyweave.git
    cd whimsyweave
    ```

2.  **Install Ruby Gems:**
    Install all required Ruby gems using Bundler:
    ```bash
    bundle install
    ```

3.  **Install JavaScript Dependencies:**
    Install frontend dependencies using Yarn:
    ```bash
    yarn install
    ```

4.  **Database Setup:**
    WhimsyWeave uses PostgreSQL. You'll need to configure your `config/database.yml` if your local PostgreSQL setup isn't standard (e.g., different username/password). By default, it expects a local user with access.

    *   **Create Databases:**
        ```bash
        rails db:create
        ```
    *   **Run Migrations:**
        ```bash
        rails db:migrate
        ```
    *   **Seed Initial Data (Optional but Recommended):**
        To populate your database with some initial users and sample data for testing, run the seed file:
        ```bash
        rails db:seed
        ```
        *(Note: Check `db/seeds.rb` for details on what data is created, including default admin credentials if applicable.)*

5.  **Environment Variables:**
    WhimsyWeave uses environment variables for sensitive data (e.g., API keys, secret keys). We recommend using `dotenv-rails` for local development.

    *   Create a `.env` file in the root directory of the project:
        ```bash
        touch .env
        ```
    *   Populate it with necessary variables. A `.env.example` file should be provided in the repository with a list of required variables.
        ```
        # Example .env content
        RAILS_MASTER_KEY=your_rails_master_key_here
        SECRET_KEY_BASE=your_long_random_string_here
        DEVISE_SECRET_KEY=your_another_long_random_string_here
        # Active Storage configuration (e.g., for Amazon S3 in production)
        # S3_ACCESS_KEY_ID=
        # S3_SECRET_ACCESS_KEY=
        # S3_REGION=
        # S3_BUCKET=
        # For local development, Active Storage defaults to :local, so S3 keys might not be needed.

        # Any third-party API keys (e.g., for OAuth providers)
        GITHUB_APP_ID=
        GITHUB_APP_SECRET=
        ```
    *   You can generate `SECRET_KEY_BASE` and `DEVISE_SECRET_KEY` using `rails secret`. For `RAILS_MASTER_KEY`, you can copy it from `config/credentials.yml.enc` if provided by the project maintainers, or generate a new one using `EDITOR=vim rails credentials:edit` (or your preferred editor).

6.  **Start the Rails Server:**
    Once all dependencies are installed and the database is set up, you can start the Rails server:
    ```bash
    rails s
    ```
    The application should now be accessible in your web browser at `http://localhost:3000`.

7.  **Run Tests (Optional but Recommended):**
    To ensure everything is working correctly and to verify the integrity of the codebase, run the test suite:
    ```bash
    bundle exec rspec
    ```

### Using Docker (Alternative Installation)

For a more isolated and consistent development environment, you can use Docker Compose.

1.  **Install Docker & Docker Compose:**
    Ensure Docker Desktop (for macOS/Windows) or Docker Engine and Docker Compose (for Linux) are installed and running on your system.

2.  **Build and Run Services:**
    From the project root, run:
    ```bash
    docker-compose build
    docker-compose up
    ```
    This will build the Docker images (if not already built) and start the web server, database, and any other services defined in `docker-compose.yml`.

3.  **Database Setup within Docker:**
    Once the containers are up, you'll need to run database commands inside the web container:
    ```bash
    docker-compose run web rails db:create
    docker-compose run web rails db:migrate
    docker-compose run web rails db:seed # Optional: Seed data
    ```

4.  **Access the Application:**
    The application will be available at `http://localhost:3000`.

### Troubleshooting

*   **`Webpacker::Manifest::MissingEntryError` or similar JavaScript errors:** Try running `yarn install` again, or `rails assets:clobber && rails assets:precompile` if you suspect asset issues.
*   **PostgreSQL connection errors:** Check your `config/database.yml` and ensure your PostgreSQL server is running and accessible with the specified credentials.
*   **Missing Ruby Gems:** Run `bundle install` to ensure all gems are installed.
*   **Slow `rails s` startup:** If you have many assets, `sprockets` or `webpacker` might take time. Consider precompiling assets for development if it's consistently slow, though usually not recommended.
*   **`ActiveStorage::FileNotFoundError`:** Ensure your Active Storage configuration is correct and that the necessary storage service (local or cloud) is accessible.

If you encounter any issues not covered here, please open an issue on our GitHub repository.

## 🤝 Contributing

We welcome contributions from everyone! WhimsyWeave thrives on community input and collaboration. Whether you're fixing a bug, adding a new feature, improving documentation, or refining the user interface, your efforts are highly valued.

### Code of Conduct

Please note that this project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project, you agree to abide by its terms. We expect all contributors to follow this code of conduct.

### How to Contribute

1.  **Fork the Repository:** Start by forking the `whimsyweave` repository to your GitHub account.

2.  **Clone Your Fork:** Clone your forked repository to your local machine:
    ```bash
    git clone https://github.com/your-username/whimsyweave.git
    cd whimsyweave
    ```

3.  **Create a New Branch:** Always create a new branch for your changes. This keeps the main branch clean and makes pull requests easier to manage.
    ```bash
    git checkout -b feature/your-feature-name-or-bugfix/issue-number
    ```
    *   For features, use `feature/descriptive-name`.
    *   For bug fixes, use `bugfix/issue-number-descriptive-name`.
    *   For documentation, use `docs/descriptive-name`.

4.  **Set Upstream (Optional but Recommended):** Link your local repository to the original `whimsyweave` repository:
    ```bash
    git remote add upstream https://github.com/your-org/whimsyweave.git
    ```
    This allows you to easily pull updates from the original repository:
    ```bash
    git pull upstream main
    ```

5.  **Make Your Changes:**
    *   Implement your feature, fix your bug, or improve the documentation.
    *   Ensure your code adheres to the existing coding style and conventions (we use RuboCop).
    *   **Write Tests:** For any new features or bug fixes, please write corresponding tests to ensure functionality and prevent regressions.

6.  **Run Tests:** Before committing, make sure all tests pass:
    ```bash
    bundle exec rspec
    ```
    And if applicable, run any JavaScript tests.

7.  **Format Code (RuboCop):**
    Ensure your Ruby code conforms to our style guide by running RuboCop:
    ```bash
    bundle exec rubocop -a
    ```
    This command will automatically fix most style violations.

8.  **Commit Your Changes:**
    Write clear, concise commit messages that explain the purpose of your changes. A good commit message typically follows the conventional commits format (e.g., `feat: add user profile page`, `fix: resolve login issue #123`).
    ```bash
    git add .
    git commit -m "feat: Add user dashboard view"
    ```

9.  **Push Your Branch:**
    Push your changes to your forked repository on GitHub:
    ```bash
    git push origin feature/your-feature-name
    ```

10. **Create a Pull Request (PR):**
    *   Go to your forked repository on GitHub.
    *   You should see a banner indicating a new branch was pushed and an option to "Compare & pull request".
    *   Fill out the PR template thoroughly:
        *   **Title:** A concise summary of your changes.
        *   **Description:** Explain the changes you made, why you made them, and any relevant context. Reference any issues it closes (e.g., `Closes #123`).
        *   **Screenshots/Gifs (if applicable):** Visuals are helpful for UI changes.
        *   **Testing:** Describe how you tested your changes.
    *   Submit your pull request!

### Development Workflow

Our development process generally follows these steps:

*   **Discussion:** New features or significant changes often start with a discussion in a GitHub issue to gather feedback and align on the approach.
*   **Issue Assignment:** Issues are assigned to specific team members or contributors.
*   **Branching:** Work is done on feature branches.
*   **Pull Request:** Once a feature or fix is complete, a PR is opened.
*   **Code Review:** PRs are reviewed by other contributors for quality, correctness, and adherence to standards.
*   **CI/CD:** Automated tests run on PRs to catch regressions.
*   **Merge:** Approved PRs are merged into `main`.
*   **Deployment:** `main` is periodically deployed to staging and then production environments.

### Good First Issues

If you're looking to get started, check out issues labeled `good first issue` on our GitHub repository. These are typically smaller tasks that are well-suited for new contributors.

### Reporting Bugs

If you find a bug, please open a new issue on GitHub. Include:
*   **Clear, descriptive title:** Summarize the bug.
*   **Steps to reproduce:** How can we replicate the issue?
*   **Expected behavior:** What did you expect to happen?
*   **Actual behavior:** What actually happened?
*   **Screenshots/video (if applicable):** Visuals can be very helpful.
*   **Environment:** Your operating system, browser, Ruby/Rails versions, etc.

### Suggesting Enhancements

Have an idea for a new feature or an improvement? We'd love to hear it! Open a new issue and:
*   **Describe the feature:** Explain what it is and how it works.
*   **Why is it needed?** What problem does it solve or what value does it add?
*   **Potential solutions:** (Optional) If you have ideas on how to implement it.

Thank you for considering contributing to WhimsyWeave! Your involvement helps us make this project better for everyone.

## 🛠 Technologies Used

WhimsyWeave is a modern Ruby on Rails application leveraging a robust stack of technologies to deliver a high-performance, scalable, and delightful user experience.

### Backend
*   **Ruby:** `3.2.2` - The elegant and powerful programming language.
*   **Ruby on Rails:** `7.1.3.2` - The full-stack web application framework, providing convention over configuration.
    *   **Active Record:** ORM for database interaction.
    *   **Active Storage:** For handling file uploads (images, videos, documents) to local disk, Amazon S3, Google Cloud Storage, or Azure Storage.
    *   **Action Mailer:** For sending emails (e.g., welcome emails, notifications, password resets).
    *   **Action Cable:** For real-time functionality (e.g., live notifications, chat features) via WebSockets.
*   **Database:**
    *   **PostgreSQL:** `14+` - Our primary relational database, chosen for its reliability, advanced features, and performance.
    *   **Redis:** Used for caching, background job queues (Sidekiq), and Action Cable subscriptions.

### Frontend
*   **HTML5 & CSS3:** The foundation of the web interface.
*   **Tailwind CSS:** A utility-first CSS framework for rapidly building custom designs directly in your markup. We leverage its flexibility for a highly customizable and responsive UI.
*   **JavaScript:**
    *   **Stimulus.js:** A modest JavaScript framework by Basecamp (creators of Rails) for adding sprinkle of JavaScript to your HTML, providing reactive and performant UI components.
    *   **esbuild:** Modern JavaScript bundler, integrated via `jsbundling-rails` for fast asset compilation.
    *   **Yarn:** JavaScript package manager.
*   **Hotwire (Turbo, Stimulus):** A modern approach to building fast, rich web applications without writing much JavaScript, leveraging server-rendered HTML.

### Testing
*   **RSpec:** A behavior-driven development (BDD) framework for Ruby, used for unit, integration, and feature tests.
*   **Capybara:** For simulating user interactions in a web browser, used for feature/system tests.
*   **FactoryBot:** A library for creating test data factories, making test setup clean and concise.
*   **Faker:** For generating realistic fake data in tests and seeds.
*   **Shoulda Matchers:** A set of simple one-liner tests for common Rails functionality.

### Development & DevOps Tools
*   **Bundler:** Ruby gem dependency management.
*   **RuboCop:** A Ruby static code analyzer and code formatter, ensuring consistent code style across the project.
*   **dotenv-rails:** For loading environment variables from a `.env` file in development.
*   **Pry-Rails:** An enhanced IRB (Interactive Ruby Shell) for debugging.
*   **Sidekiq:** A high-performance background job processor for Ruby, powered by Redis, used for tasks like sending emails, processing image uploads, or generating reports asynchronously.
*   **Git:** Version control system.
*   **GitHub:** For source code hosting, issue tracking, and collaboration.
*   **Docker & Docker Compose:** For containerization and consistent development/deployment environments.

### Deployment & Infrastructure (Planned)
*   **Heroku / DigitalOcean / AWS:** Common cloud platforms for deploying Rails applications.
*   **Nginx / Puma:** Web server and application server combination for production.
*   **Let's Encrypt:** For free SSL/TLS certificates.

This carefully selected tech stack allows WhimsyWeave to be robust, maintainable, scalable, and a pleasure to develop on.

## 🗺️ Project Structure

Understanding the project's directory structure is key to navigating the codebase efficiently. Here's an overview of the most important directories and their purposes in WhimsyWeave:

*   **`app/`**: The heart of a Rails application, containing the core logic.
    *   **`app/assets/`**: Contains static assets like stylesheets (`stylesheets/`), JavaScript files (`javascripts/`), and images (`images/`).
    *   **`app/channels/`**: Action Cable channels for real-time features.
    *   **`app/controllers/`**: Handles incoming web requests, processes data, and orchestrates the view rendering.
        *   `concerns/`: Modules for common controller logic.
    *   **`app/helpers/`**: Ruby modules with helper methods for views.
    *   **`app/javascript/`**: Modern JavaScript files, managed by `jsbundling-rails` and `esbuild`, including Stimulus controllers.
        *   `controllers/`: Stimulus controllers for dynamic frontend behavior.
    *   **`app/mailers/`**: Logic for sending emails.
    *   **`app/models/`**: Defines the application's data models and business logic, interacting with the database via Active Record.
        *   `concerns/`: Modules for common model logic.
    *   **`app/views/`**: Contains ERB templates that generate the HTML responses for users.
        *   `layouts/`: Application layout templates (e.g., `application.html.erb`).
        *   `shared/`: Reusable partials across different views.
*   **`bin/`**: Executable scripts, like `rails` and `rake`.
*   **`config/`**: Configuration files for the Rails application.
    *   `application.rb`: Main application configuration.
    *   `database.yml`: Database connection settings.
    *   `routes.rb`: Defines all application routes.
    *   `environments/`: Environment-specific configurations (development, test, production).
    *   `initializers/`: Runs code on application startup.
    *   `locales/`: Internationalization (i18n) translation files.
    *   `credentials.yml.enc`: Encrypted secrets for production.
*   **`db/`**: Database-related files.
    *   `migrate/`: Database schema migration files.
    *   `schema.rb`: The current database schema definition.
    *   `seeds.rb`: Seed data for populating the database.
*   **`lib/`**: Library modules and classes that don't fit into `app/` but are application-specific (e.g., custom rake tasks).
    *   `tasks/`: Custom Rake tasks.
*   **`log/`**: Application log files.
*   **`node_modules/`**: JavaScript packages installed by Yarn.
*   **`public/`**: Publicly accessible static files (e.g., `favicon.ico`, static error pages).
*   **`spec/`**: Test files for RSpec, mirroring the `app/` directory structure.
    *   `factories/`: FactoryBot definitions for test data.
    *   `support/`: Helper files for testing.
*   **`storage/`**: Local storage for Active Storage (e.g., uploaded files).
*   **`tmp/`**: Temporary files generated during runtime.
*   **`vendor/`**: Third-party code or assets not managed by Bundler or Yarn.
*   **`.env`**: (Ignored by Git) Local environment variables.
*   **`.gitattributes`**, **`.gitignore`**: Git configuration files.
*   **`.rubocop.yml`**: RuboCop configuration for code style.
*   **`Gemfile`**, **`Gemfile.lock`**: Ruby gem dependencies.
*   **`package.json`**, **`yarn.lock`**: JavaScript package dependencies.
*   **`README.md`**: This file!

This structure adheres to standard Rails conventions, making it easy for developers familiar with Rails to jump in and contribute.

## 🚀 Deployment

While the primary focus of this README is local development, understanding the deployment process is crucial for taking WhimsyWeave live. This section provides a high-level overview of a typical deployment strategy.

### General Considerations

*   **Environment Variables:** All sensitive information (API keys, database credentials, secret keys) should be stored as environment variables in your deployment environment, not hardcoded in the repository.
*   **Asset Precompilation:** Rails assets (CSS, JavaScript, images) need to be compiled for production. This generates optimized, fingerprinted files.
    ```bash
    RAILS_ENV=production bundle exec rails assets:precompile
    ```
*   **Database Migrations:** Ensure your production database is up-to-date with the latest schema changes.
    ```bash
    RAILS_ENV=production bundle exec rails db:migrate
    ```
*   **Web Server:** A production-ready web server like Puma, Passenger, or Unicorn.
*   **Background Jobs:** If using Sidekiq, ensure it's running as a separate process in production.
*   **SSL/TLS:** Always use HTTPS in production for security.
*   **Monitoring & Logging:** Set up robust monitoring and logging to track application performance and errors.

### Example: Deploying to Heroku (Common for Rails Apps)

Heroku provides a straightforward platform for deploying Rails applications.

1.  **Heroku CLI:** Ensure you have the Heroku CLI installed and are logged in.
    ```bash
    heroku login
    ```
2.  **Create a Heroku App:**
    ```bash
    heroku create whimsyweave-prod-your-name # Choose a unique name
    ```
    This command will also set up a Git remote named `heroku`.

3.  **Provision Add-ons:**
    *   **PostgreSQL Database:**
        ```bash
        heroku addons:create heroku-postgresql:hobby-dev
        ```
    *   **Redis (for Sidekiq/Cache/Action Cable):**
        ```bash
        heroku addons:create heroku-redis:hobby-dev
        ```
    *   **Image Uploads (Active Storage):** Configure Active Storage to use an S3-compatible service (e.g., AWS S3).
        ```bash
        # Set S3 credentials and bucket name
        heroku config:set AWS_ACCESS_KEY_ID="your_key_id" AWS_SECRET_ACCESS_KEY="your_secret_access_key" AWS_REGION="your_region" S3_BUCKET="your_s3_bucket_name"
        # Ensure config/storage.yml is set up to use :amazon for production
        ```

4.  **Set Environment Variables:**
    Set `RAILS_MASTER_KEY` and other necessary secrets.
    ```bash
    heroku config:set RAILS_MASTER_KEY="$(cat config/master.key)"
    heroku config:set SECRET_KEY_BASE="$(rails secret)" # Generate a new one for production
    heroku config:set DEVISE_SECRET_KEY="$(rails secret)" # Generate a new one for production
    # Any OAuth keys, etc.
    heroku config:set GITHUB_APP_ID="your_github_id" GITHUB_APP_SECRET="your_github_secret"
    ```

5.  **Configure Procfile:**
    Create a `Procfile` in your project root to tell Heroku how to run your app:
    ```
    web: bundle exec puma -C config/puma.rb
    release: bundle exec rails db:migrate
    worker: bundle exec sidekiq -C config/sidekiq.yml
    ```
    *   `web`: Runs the main web server.
    *   `release`: Runs database migrations during deployment.
    *   `worker`: Runs the Sidekiq background job processor (scale this separately).

6.  **Push to Heroku:**
    Deploy your code to Heroku:
    ```bash
    git push heroku main
    ```
    Heroku will detect your Rails app, install dependencies, precompile assets, and run the `release` command.

7.  **Scale Processes:**
    After deployment, you might need to scale your web and worker processes.
    ```bash
    heroku ps:scale web=1 worker=1
    ```

8.  **Open the App:**
    ```bash
    heroku open
    ```

This is a simplified guide. For more complex deployments or other platforms (AWS, DigitalOcean, Kubernetes), refer to specific documentation for those services and consider using tools like Capistrano for automated deployments.

## 🛣️ Roadmap

WhimsyWeave is a continually evolving platform. We have an exciting roadmap ahead, filled with features and improvements designed to enhance the creative experience. Here's a glimpse into what's planned for future iterations:

### Short-Term Goals (Next 3-6 Months)

*   **Enhanced User Search & Discovery:**
    *   Implement advanced search filters for projects (by category, tag, media type, popularity).
    *   Introduce a "Discover" page with trending and featured content.
*   **Improved Notifications System:**
    *   Real-time notifications for likes, comments, new followers, and direct messages.
    *   Configurable notification preferences for users (email, in-app).
*   **Performance Optimizations:**
    *   Further refine database queries and implement more aggressive caching strategies.
    *   Optimize image loading with lazy loading and responsive image solutions.
*   **UI/UX Enhancements:**
    *   Refine existing components and flows based on user feedback.
    *   Introduce more interactive elements using Stimulus.js.
*   **Dark Mode Support:** Provide an alternative theme for users who prefer darker interfaces.
*   **Content Moderation Tools v2:** Expand admin tools for content review, reporting, and moderation with clearer workflows.

### Mid-Term Goals (Next 6-12 Months)

*   **Direct Messaging Improvements:**
    *   Introduce threaded conversations and media sharing within messages.
    *   Notifications for unread messages.
*   **Collaboration Features:**
    *   Ability for users to invite collaborators on projects.
    *   Shared workspaces for creative teams.
*   **Monetization Pathways (Creator Support):**
    *   **Subscription Tiers:** Allow creators to offer monthly/annual subscriptions for exclusive content or access.
    *   **Tip Jar/Donations:** A simple "buy me a coffee" feature.
    *   **Digital Product Storefront:** Basic e-commerce functionality for selling digital goods directly.
*   **Analytics for Creators:** Provide creators with basic insights into their project views, engagement, and audience demographics.
*   **Embeddable Projects:** Allow creators to easily embed their WhimsyWeave projects onto external websites.

### Long-Term Vision (12+ Months & Beyond)

*   **Advanced AI/ML Integrations:**
    *   Content recommendation engine for personalized discovery.
    *   AI-powered tools to assist creators (e.g., tagging suggestions, image enhancement).
*   **Multi-language Support (i18n):** Make WhimsyWeave accessible to a global audience.
*   **Mobile Applications:** Native iOS and Android applications.
*   **API for Developers:** A public API to allow third-party integrations and extensions.
*   **Live Streaming/Webinars:** Features for creators to host live events.
*   **Advanced E-commerce:** Full-fledged e-commerce platform for digital and potentially physical goods.
*   **NFT Integration:** Explore opportunities for creators to tokenise and sell unique digital assets.

This roadmap is dynamic and subject to change based on community feedback, technological advancements, and strategic priorities. We encourage contributors to engage in discussions on GitHub issues to help shape the future of WhimsyWeave. Your ideas are invaluable!

## 👥 Team & Acknowledgments

WhimsyWeave - JTZOUH4 is the culmination of passionate effort and dedication. We extend our sincerest gratitude to everyone who has contributed to its development and success.

### Core Development Team

*   **[Your Name/Team Lead]** - Project Architect & Lead Developer ([GitHub Profile](https://github.com/your-github-profile))
*   **[Contributor 1 Name]** - Backend Developer ([GitHub Profile](https://github.com/contributor1))
*   **[Contributor 2 Name]** - Frontend Developer & UI/UX Specialist ([GitHub Profile](https://github.com/contributor2))
*   **[Contributor 3 Name]** - Database & DevOps Engineer ([GitHub Profile](https://github.com/contributor3))
*   **[Contributor 4 Name]** - Quality Assurance & Documentation ([GitHub Profile](https://github.com/contributor4))

*(Please replace these placeholders with actual names and links. For an individual project, it would be "My Name - Solo Developer & Project Lead.")*

### Special Thanks

We are deeply grateful to the following:

*   **The Ruby on Rails Community:** For building and maintaining such an incredible framework and ecosystem.
*   **Open Source Contributors:** To the countless individuals and teams behind the gems, libraries, and tools that make WhimsyWeave possible.
*   **Early Testers & Feedback Providers:** Your insights and bug reports have been invaluable in shaping the platform.
*   **Our Mentors and Advisors:** For their guidance and wisdom throughout the development journey.
*   **Our Families and Friends:** For their unwavering support and patience.

Without the collective efforts and support of this amazing community, WhimsyWeave would not be where it is today. Thank you!

## 📝 License

This project is licensed under the **MIT License**.

A short and simple permissive license. It lets people do anything they want with your code as long as they provide attribution and don’t hold you liable.

```
MIT License

Copyright (c) [YYYY] [Your Name or Organization]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

For the full license text, please see the `LICENSE` file in the project root.

## 📞 Contact

Have questions, suggestions, or just want to connect? We'd love to hear from you!

*   **General Inquiries & Support:** [support@whimsyweave.com](mailto:support@whimsyweave.com)
*   **Bug Reports & Feature Requests:** Please use the [GitHub Issues](https://github.com/your-org/whimsyweave/issues) page.
*   **Connect on Social Media:**
    *   Twitter: [@WhimsyWeaveHQ](https://twitter.com/WhimsyWeaveHQ)
    *   LinkedIn: [WhimsyWeave](https://www.linkedin.com/company/whimsyweave)
*   **Project Maintainer (for direct inquiries):**
    *   [Your Name] - [your.email@example.com](mailto:your.email@example.com)

We strive to respond to all inquiries as quickly as possible. Your feedback is crucial to the continued improvement of WhimsyWeave!

---
**Thank you for your interest in WhimsyWeave - JTZOUH4! We hope you enjoy building and creating with us.**
---