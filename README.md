# Django Blog Application

A feature-rich blog application built with Django that includes post management, comments, tagging, search functionality, and RSS feeds.

## Features

- Post creation and management with draft/published status
- Comment system for blog posts
- Post tagging using django-taggit
- Similar posts suggestions
- Post sharing via email
- RSS feed for latest posts
- Advanced search with PostgreSQL trigram similarity
- Markdown support for post content
- Pagination for post listings

## Technical Stack

- Python 3.12
- Django 5.0
- PostgreSQL (with trigram extension)
- django-taggit for tagging
- Markdown for content formatting

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd blog
```

2. Install requirements:

```markdown
pip install -r requirements.txt
```

3. Configure the database in your `.env` file:

```env
DB_NAME=your_db_name
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_HOST=your_db_host
DB_PORT=your_db_port
```

4. Run migrations:

```bash
python manage.py migrate
```

5. Create a superuser:

```bash
python manage.py createsuperuser
```

6. Run the development server:

```bash
python manage.py runserver
```

## Features in Detail

### Blog Posts

- Title, slug, author, body content
- Draft/Published status
- Tagging functionality
- Similar posts suggestion based on shared tags

### Comments

- Comment system with name, email, and body
- Active/Inactive comment status
- Comment moderation through admin interface

### Search

- PostgreSQL full-text search
- Trigram similarity for better search results

### Additional Features

- RSS feed for latest posts
- Email sharing functionality
- Markdown support for post content
- Template tags for latest posts and most commented posts
- Pagination with customizable posts per page

## Directory Structure

The project follows a standard Django directory structure:

```
blog/
├── admin.py         # Admin interface configuration
├── forms.py         # Form definitions
├── models.py        # Database models
├── urls.py          # URL routing
├── views.py         # View logic
├── templates/       # HTML templates
├── static/          # Static files (CSS, JS)
└── templatetags/    # Custom template tags
```
