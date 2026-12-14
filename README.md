Ex 03 - CRUD Web Application Development Using Django

AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

DESIGN STEPS

Step 1: Create a Django project and an application.

Step 2:Define the Student model with the required fields (Name and Email).

Step 3:Run migrations to create the database table.

Step 4:Configure URL routing for Home, Add, Update, and Delete operations.

Step 5:Create the home() view to retrieve and display all student records.

Step 6:Create the add() view to insert a new student record into the database.

Step 7:Create the update() view to modify an existing student record using its ID.

Step 8:Create the delete() view to remove a student record using its ID.

Step 9:Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.

Step 10:Run the Django development server and perform all CRUD operations through the web browser.

PROGRAM
```student_project/urls.py```
```
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('students.urls')),
]
```
```students/models.py```
```
from django.db import models


class Student(models.Model):
    """Student record stored in SQLite."""

    roll_number = models.CharField(max_length=20, unique=True)
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)
    course = models.CharField(max_length=100)
    age = models.PositiveIntegerField()

    def __str__(self):
        return f'{self.roll_number} - {self.name}'

```
```students/views.py```
```
from django.urls import reverse_lazy
from django.views.generic import CreateView, DeleteView, ListView, UpdateView

from .models import Student


class StudentFormMixin:
    """Shared configuration for Student Create and Update views."""

    model = Student
    fields = ['roll_number', 'name', 'email', 'course', 'age']
    template_name = 'students/student_form.html'
    success_url = reverse_lazy('student_list')


class StudentList(ListView):
    model = Student
    template_name = 'students/student_list.html'
    context_object_name = 'students'


class StudentCreate(StudentFormMixin, CreateView):
    extra_context = {'title': 'Add Student'}


class StudentUpdate(StudentFormMixin, UpdateView):
    extra_context = {'title': 'Edit Student'}


class StudentDelete(DeleteView):
    model = Student
    template_name = 'students/student_confirm_delete.html'
    success_url = reverse_lazy('student_list')
```
```students/urls.py```
```
from django.urls import path
from . import views

urlpatterns = [
    path('', views.StudentList.as_view(), name='student_list'),
    path('add/', views.StudentCreate.as_view(), name='student_create'),
    path('edit/<int:pk>/', views.StudentUpdate.as_view(), name='student_update'),
    path('delete/<int:pk>/', views.StudentDelete.as_view(), name='student_delete'),
]
```
```students/admin.py```
```
from django.contrib import admin
from .models import Student

admin.site.register(Student)
```
```students/templates/students/base.html```
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Student CRUD - Django</title>
</head>
<body>
    <h1>Student Record Manager</h1>
    <nav>
        <a href="{% url 'student_list' %}">All Students</a> |
        <a href="{% url 'student_create' %}">Add Student</a>
    </nav>
    <hr>
    {% block content %}{% endblock %}
</body>
</html>
```students/templates/students/student_list.html```
```


OUTPUT
<img width="1024" height="640" alt="image" src="https://github.com/user-attachments/assets/2ce64844-3dfd-4b4d-b58a-9ac1037c479e" />
<img width="1024" height="680" alt="image" src="https://github.com/user-attachments/assets/e40bf07b-4a03-4c40-88fc-1af7e543270d" />
<img width="1024" height="640" alt="image" src="https://github.com/user-attachments/assets/4bab2f8c-a998-4b49-b1ea-450fef0e9c5a" />
<img width="1024" height="680" alt="image" src="https://github.com/user-attachments/assets/950025e9-62e7-42d1-b7c0-f60fea0b5efe" />


RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

