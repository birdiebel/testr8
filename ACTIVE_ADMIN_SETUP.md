# Active Admin Setup for Rails 8.0.4

This Rails application includes Active Admin with Devise authentication.

## Admin Access

- URL: `http://localhost:3000/admin`
- Default credentials (development only):
  - Email: `admin@example.com`
  - Password: `password`

## Setup Instructions

1. Install dependencies:
   ```bash
   bundle install
   ```

2. Setup the database:
   ```bash
   bin/rails db:create db:migrate db:seed
   ```

3. Build Active Admin assets:
   ```bash
   bin/build-active-admin-assets
   ```

4. Start the Rails server:
   ```bash
   bin/dev
   ```

## Building Assets

Active Admin uses SCSS stylesheets that need to be compiled. Run the build script whenever you modify Active Admin styles:

```bash
bin/build-active-admin-assets
```

## Technologies

- **Devise** (~> 4.9): User authentication
- **Active Admin** (3.4.0): Admin interface
- **Dartsass Rails**: SCSS compilation for Active Admin styles
- **Rails** (8.0.4)
