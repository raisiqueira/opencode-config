# Django Backend Development Guidelines

## Overview

This skill provides comprehensive guidelines for Django backend development following best practices for:
- Clean architecture (Views → Services → Models)
- Django ORM optimization
- Security and error handling
- Testing strategies
- Performance optimization

## When to Use This Skill

- Creating or modifying Django models, views, serializers
- Implementing API endpoints
- Database operations and migrations
- Writing Django tests
- Refactoring backend code

## Core Principles

### 1. Architecture Pattern: Views → Services → Models

**Never put business logic in views.** Views should only handle:
- Request/response formatting
- Input validation
- Calling service layer methods
- Returning appropriate HTTP responses

```python
# ✅ GOOD: Thin view, delegates to service
class UserRegistrationView(APIView):
    def post(self, request):
        serializer = UserRegistrationSerializer(data=request.data)
        if not serializer.is_valid():
            return Response(serializer.errors, status=400)

        try:
            user = UserService.create_user(serializer.validated_data)
            return Response(UserSerializer(user).data, status=201)
        except ValidationError as e:
            return Response({'error': str(e)}, status=400)

# ❌ BAD: Business logic in view
class UserRegistrationView(APIView):
    def post(self, request):
        # Don't do this! Logic belongs in service layer
        if User.objects.filter(email=request.data['email']).exists():
            return Response({'error': 'Email exists'}, status=400)

        user = User.objects.create_user(...)
        # More business logic here...
        return Response(...)
```

**Service Layer** contains all business logic:
- Data validation beyond Django form/serializer validation
- Business rules enforcement
- Coordinating multiple models
- External API calls
- Complex calculations

```python
# services/user_service.py
class UserService:
    @staticmethod
    def create_user(validated_data):
        """Create a new user with business logic."""
        email = validated_data['email']

        # Business logic: Check for existing users
        if User.objects.filter(email=email).exists():
            raise ValidationError("Email already registered")

        # Business logic: Generate username from email
        username = email.split('@')[0]

        # Business logic: Set default preferences
        user = User.objects.create_user(
            username=username,
            email=email,
            password=validated_data['password']
        )

        # Business logic: Create user profile
        UserProfile.objects.create(user=user, preferences={})

        # Business logic: Send welcome email
        send_welcome_email.delay(user.id)

        return user
```

### 2. Model Best Practices

Models should be:
- Simple data containers with minimal logic
- Using custom managers for query logic
- Using model methods only for single-instance operations

```python
# ✅ GOOD: Clean model with custom manager
class UserManager(models.Manager):
    def active_users(self):
        return self.filter(is_active=True, email_verified=True)

    def get_by_email(self, email):
        return self.get(email__iexact=email)

class User(AbstractUser):
    email = models.EmailField(unique=True)
    email_verified = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    objects = UserManager()

    class Meta:
        db_table = 'users'
        indexes = [
            models.Index(fields=['email']),
            models.Index(fields=['created_at']),
        ]

    def __str__(self):
        return self.email

    def get_full_name(self):
        """Single-instance operation."""
        return f"{self.first_name} {self.last_name}".strip()
```

### 3. Error Handling & Logging

**Always wrap risky operations in try/except blocks:**

```python
import logging

logger = logging.getLogger(__name__)

class UserService:
    @staticmethod
    def create_user(validated_data):
        try:
            user = User.objects.create_user(**validated_data)
            UserProfile.objects.create(user=user)
            return user
        except IntegrityError as e:
            logger.exception("Database integrity error creating user")
            raise ValidationError("Unable to create user. Email may already exist.")
        except Exception as e:
            logger.exception("Unexpected error creating user")
            raise
```

**For views, always return proper status codes:**

```python
# ✅ GOOD: Proper error handling with status codes
class UserDetailView(APIView):
    def get(self, request, user_id):
        try:
            user = User.objects.get(id=user_id)
            return Response(UserSerializer(user).data)
        except User.DoesNotExist:
            return Response(
                {'error': 'User not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        except Exception as e:
            logger.exception(f"Error fetching user {user_id}")
            return Response(
                {'error': 'Internal server error'},
                status=status.HTTP_500_INTERNAL_SERVER_ERROR
            )
```

### 4. Security Checklist

**Every view must check:**
- ✅ Authentication (user is logged in)
- ✅ Authorization (user has permission)
- ✅ Input validation (data is valid)
- ✅ CSRF protection (for state-changing operations)
- ✅ SQL injection prevention (use ORM, not raw SQL)
- ✅ XSS prevention (escape output in templates)

```python
from rest_framework.permissions import IsAuthenticated
from rest_framework.decorators import permission_classes

@permission_classes([IsAuthenticated])
class UserProfileView(APIView):
    def get(self, request, user_id):
        # ✅ Authorization check
        if request.user.id != user_id and not request.user.is_staff:
            return Response(
                {'error': 'Permission denied'},
                status=status.HTTP_403_FORBIDDEN
            )

        # Continue with logic...
```

**Never trust user input:**

```python
# ❌ BAD: Direct use of user input
User.objects.raw(f"SELECT * FROM users WHERE id = {user_id}")

# ✅ GOOD: Use ORM or parameterized queries
User.objects.filter(id=user_id).first()

# If you must use raw SQL, use parameters
User.objects.raw("SELECT * FROM users WHERE id = %s", [user_id])
```

### 5. Testing Strategy

Write tests for:
- ✅ Service layer methods (unit tests)
- ✅ API endpoints (integration tests)
- ✅ Model methods and managers
- ✅ Edge cases and error handling

```python
# tests/test_user_service.py
import pytest
from django.core.exceptions import ValidationError
from services.user_service import UserService

@pytest.mark.django_db
class TestUserService:
    def test_create_user_success(self):
        data = {
            'email': 'test@example.com',
            'password': 'secure_password'
        }
        user = UserService.create_user(data)

        assert user.email == 'test@example.com'
        assert user.userprofile is not None

    def test_create_user_duplicate_email(self):
        data = {'email': 'test@example.com', 'password': 'pass'}
        UserService.create_user(data)

        with pytest.raises(ValidationError):
            UserService.create_user(data)
```

## Quick Reference Commands

```bash
# Run Django checks
python manage.py check --deploy

# Create migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Run tests
pytest

# Run linter
ruff check .
```

## Common Patterns

### Creating a New Model

1. Define model in `models.py`
2. Create custom manager if needed
3. Add indexes in Meta class
4. Create migration: `python manage.py makemigrations`
5. Review migration file
6. Apply migration: `python manage.py migrate`
7. Add tests in `tests/test_models.py`

### Creating a New API Endpoint

1. Define serializer in `serializers.py`
2. Create service method in `services/`
3. Create view in `views.py`
4. Add URL pattern in `urls.py`
5. Add tests in `tests/test_<feature_name>.py`; e.g., `tests/test_user_api.py`
6. Document in API docs

### Optimizing a Slow Query

1. Use `django-debug-toolbar` to identify query
2. Analyze with `EXPLAIN`
3. Add `select_related()` for FK relationships
4. Add `prefetch_related()` for M2M relationships
5. Add database indexes if needed
6. Create migration for indexes
7. Re-test performance

## Anti-Patterns to Avoid

❌ **Fat views** - Business logic in views
❌ **N+1 queries** - Missing select_related/prefetch_related
❌ **Raw SQL** - Use ORM instead
❌ **Synchronous external API calls** - Use Celery tasks
❌ **Missing error handling** - Always wrap risky operations
❌ **No logging** - Log errors and important events
❌ **Missing tests** - Write tests for all business logic
❌ **Circular imports** - Keep clean dependency structure

---

**Remember**: Django is about developer happiness, but also about doing things "the Django way". Follow conventions, keep logic in the right layers, and your code will be maintainable and scalable.