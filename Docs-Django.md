# **DOCS 1337SYNDICATE**

<img width="960" alt="Django" src="https://user-images.githubusercontent.com/90345801/183492654-fd5e1ef8-5732-45f1-83af-08db192c8dbe.png">

## **Dokumentasi Django**

Didokumentasi oleh 1337Syndicate.

#

## **Pengenalan Django**

Kerangka kerja web untuk perfeksionis dengan tenggat waktu.

Django membuatnya lebih mudah untuk membangun aplikasi web yang lebih baik dengan lebih cepat dan dengan lebih sedikit kode.

Mulailah dengan Django!

Apa itu Django?

Django adalah sebuah kerangka kerja full-stack untuk membuat aplikasi web dengan menggunakan bahasa pemrograman python. Yang dimaksud dengan full-stack adalah developer dapat membuat website dengan back-end maupun front-end dari web developer tersebut hanya bisa developer bangun hanya dengan Django.

Django adalah kerangka kerja python web tingkat tinggi yang dapat dengan cepat melakukan pengembangan aplikasi dan memiliki desain pragmatis yang bersih. Django dapat membuat proses pengembangan aplikasi menjadi lebih mudah, cepat dan menghemat penggunaan kode.

Django pertamakali diluncurkan oleh Simon Willison dan Adrian Holovaty pada tahun 2003 untuk membuat webstie berita (newspaper). Nama Django diambil dari nama seorang gitaris asal Belgia dan Pranciss, yaitu Django Reinhardt.

## **Kelebihan dan Kekurangan Django framework**

- **Kelebihan**

Django ditulis menggunakan bahasa pemrograman python yang menekankan pada keterbacaan kode.

Django sudah menggunakan pendekatan “batteries included” yang artinya Django mempunyai semua hal yang diperlukan untuk mengembangkan sistem secara lengkap serta menyelesaikan tugas-tugas umum dalam pengembangan seperti user authentication, URL routing, database schema migration, dan sebagainya.

Fitur keamanan internal yang disediakan oleh Django framewrok dapat membantu pihak pengembang untuk melindungi aplikasi mereka dari berbagai macam serangan.

- **Kekurangan**

Kekurangan Django adalah tidak adanya coding conventions atau gaya penulisan. Dibandingkan bahasa pemrograman lain yang memiliki prinsip dapat diikuti oleh pengembang untuk mengembangkan web. Jadi akan sulit untuk pengembang baru untuk masuk ke dalam tim.

Django framework tidak cocok untuk projek kecil yang hanya membutuhkan beberapa fungsi dan requirements saja karena Django menggunakan banyak library yang sekali dijalankan akan memanggil banyak kode sehingga itu membutuhkan waktu dan bandhwidth yang lumayan besar.

## **Hal-hal yang akan kita pelajari di antaranya sebagai berikut:**

- Menginstal Django framework
- Membuat Django Project
- Mengatur Autentikasi Django
- Membuat Django App
- Mengatur Urls Django Project dan Urls Django App
- Membuat Templates
- Membuat Views Django
- Perulangan Django
- Percabangan Django
- Membuat Models Django
- Register Django
- Membuat Database Django
- Create, Read, Update, Delete

## **Melihat Struktur Direktori dari Django**

![Django](https://user-images.githubusercontent.com/90345801/183510575-b6737d21-9e2e-4f47-83e9-5c28f98f6ee4.png)

## **Menginstal Django framework**

![Django](https://user-images.githubusercontent.com/90345801/183510703-44bd023f-0ddc-4022-861b-08e1861cec14.png)

![Django](https://user-images.githubusercontent.com/90345801/183494607-2db9cefe-78d0-4e16-b66e-8bd8d7923d3a.png)

Menginstal django framework...
```
pip install django
```
Melakukan instalasi kerangka kerja aplikasi web.

![Django](https://user-images.githubusercontent.com/90345801/183494699-aa2fff48-eb05-4d2e-ad3f-7d9fd53cc407.png)

Sebelumnya aku telah menginstal django framework.

## **Membuat Django Project**

![Django](https://user-images.githubusercontent.com/90345801/183494932-e6c43c4b-762c-4e1f-aaf4-fe312b5b3c2c.png)

Membuat django project...
```
django-admin startproject Docs
```
Catatan... `Docs` merupakan nama dari django project milik kita.

![Django](https://user-images.githubusercontent.com/90345801/183495189-928a6870-3854-485e-9f26-c902e06a5344.png)

![Django](https://user-images.githubusercontent.com/90345801/183495318-fafd44ef-f0b5-4c5a-9ec1-330023d812c6.png)

Menjalankan server django...

```
python manage.py runserver
```
Kita akan melihat beberapa line yang di output...

```
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).

You have 18 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.
August 07, 2022 - 01:37:10
Django version 4.0, using settings 'Docs.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.
```

Sekarang server django sedang berjalan, kita bisa melihat halaman django milik kita dengan membuka browser dan mengunjungi link http://127.0.0.1:8000/ dan kita akan melihat tulisan "The install worked successfully! Congratulations!", dengan sebuah roket meluncur.

![Django](https://user-images.githubusercontent.com/90345801/183495558-37f333f1-4381-48a8-b165-fa915327914d.png)

Selamat... Kita sudah berhasil menginstal dan membuat django project untuk memulai membangun sebuah halaman web.

## **Mengatur Autentikasi Django**

![Django](https://user-images.githubusercontent.com/90345801/183496215-dd9eef02-03dc-4221-af14-10ac1a4746b3.png)

![Django](https://user-images.githubusercontent.com/90345801/183496310-f1bc70cf-44a0-4119-9084-24ef085b4b54.png)

![Django](https://user-images.githubusercontent.com/90345801/183496369-8bfc84c2-fabb-421a-b916-0ebac9a31120.png)

![Django](https://user-images.githubusercontent.com/90345801/183496477-13cd4cd4-78a4-4dd4-a098-6d9e02f1e478.png)

![Django](https://user-images.githubusercontent.com/90345801/183496532-cd58757b-33a2-474b-9744-0c2266bfe12e.png)

![Django](https://user-images.githubusercontent.com/90345801/183496614-2ced5a98-5753-4457-9e80-eed74c3630df.png)

Menjalankan migrasi...

```
python manage.py migrate
```

Django akan melakukan migrasi untuk membawa semua pemindahan tempat yang belum diberlakukan.

![Django](https://user-images.githubusercontent.com/90345801/183496702-9374c918-ae8d-47b0-b1e4-117c332ea954.png)

![Django](https://user-images.githubusercontent.com/90345801/183496754-aa812fc0-f9b4-48f6-919d-7dcb4fcb114c.png)

Membuat akun django...

```
python manage.py createsuperuser
```

Django akan membuat akun untuk pengguna.

![Django](https://user-images.githubusercontent.com/90345801/183496835-661f62c6-7e41-4fd7-9ca6-d61347e8d57b.png)

Akun pengguna berhasil dibuat.

![Django](https://user-images.githubusercontent.com/90345801/183496879-70747e14-38ee-4892-8ff1-c7be126efa5c.png)

```
http://127.0.0.1:8000/admin/login/?next=/admin/
```

![Django](https://user-images.githubusercontent.com/90345801/183496914-a63023c2-e14e-45d5-a135-5a04c8f7a760.png)

![Django](https://user-images.githubusercontent.com/90345801/183496961-802173b3-6517-4963-938c-4075a3b1faa2.png)

Halaman akun dari django.

## **Membuat Django App**

![Django](https://user-images.githubusercontent.com/90345801/183499067-fcd69ff6-6aa0-4685-b5d8-0be9281e0cce.png)

![Django](https://user-images.githubusercontent.com/90345801/183499137-9508e156-4451-4d3f-8c85-46ad360bc62e.png)

Membuat django app...

```
django-admin startapp DocsApp
```

Catatan... `DocsApp` merupakan nama dari django app milik kita.

![Django](https://user-images.githubusercontent.com/90345801/183499188-a0224789-f0cc-4e07-bc17-a3e8071cf31c.png)

![Django](https://user-images.githubusercontent.com/90345801/183499257-7d1fd53a-e2cb-4e45-99d2-ce27a2801720.png)

![Django](https://user-images.githubusercontent.com/90345801/183499313-af2299a4-3ea7-4461-b85e-9116b443e6b9.png)

![Django](https://user-images.githubusercontent.com/90345801/183499392-3ead3746-1e19-4044-b667-6b63de904c0d.png)

![Django](https://user-images.githubusercontent.com/90345801/183499418-8a182a0f-52df-4d32-b868-367943f0fa0c.png)

Menginstal app...

```
# Application definition

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'DocsApp',
]
```

![Django](https://user-images.githubusercontent.com/90345801/183499460-13f497a6-6e8a-4246-b766-a479894bc629.png)

![Django](https://user-images.githubusercontent.com/90345801/183499510-49820aca-ede7-4cb9-8355-43b9b4c71a56.png)

## **Mengatur Urls Django Project dan Urls Django App**

![Django](https://user-images.githubusercontent.com/90345801/183500125-e64c28fb-0a79-49a8-bae5-45820943650a.png)

![Django](https://user-images.githubusercontent.com/90345801/183500426-43129f22-0728-40f2-991b-4cfac658154f.png)

Mengatur urls...

```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include ('DocsApp.urls')),
]
```

![Django](https://user-images.githubusercontent.com/90345801/183500495-f9a27f83-2310-42f6-8464-bcac000709d1.png)

![Django](https://user-images.githubusercontent.com/90345801/183500549-42a8afa5-57e8-4949-8a1e-7443eedefbe5.png)

![Django](https://user-images.githubusercontent.com/90345801/183500615-8240751e-5212-4bbb-94af-944952395a49.png)

![Django](https://user-images.githubusercontent.com/90345801/183500654-1fddd913-18e9-40c6-885c-ae9c68d433ac.png)

## **Membuat Templates**

![Django](https://user-images.githubusercontent.com/90345801/183501019-084e746d-a1c7-45a6-9887-392d3eaf11e8.png)

![Django](https://user-images.githubusercontent.com/90345801/183501092-ddc89d93-200e-4e71-9dae-10d4205ebeab.png)

Membuat templates... menjadi kerangka kerja web, django membutuhkan cara yang nyaman untuk menghasilkan HTML secara dinamis. Pendekatan yang paling umum bergantung pada template. Sebuah template berisi bagian statis dari output HTML yang diinginkan serta beberapa sintaks khusus yang menjelaskan bagaimana konten dinamis akan dimasukkan.

![Django](https://user-images.githubusercontent.com/90345801/183501134-e0c91965-8c68-4445-a5f4-17407fe78091.png)

![Django](https://user-images.githubusercontent.com/90345801/183501317-3383420a-07c6-4831-a8e6-fad8470ff076.png)

![Django](https://user-images.githubusercontent.com/90345801/183501375-43635338-2f2e-4029-8124-9f76b738749c.png)

![Django](https://user-images.githubusercontent.com/90345801/183501461-1d89fb6a-f4b2-4c89-9f12-644aec8d4724.png)

```
<!DOCTYPE html>
<html>
    <head>
        <title>1337Syndicate | Home</title>
    </head>
    <body>
        <h1>Home</h1>
    </body>
</html>
```

![Django](https://user-images.githubusercontent.com/90345801/183501520-68a22575-ae9e-4ac6-8c10-9645a7aa6a00.png)

```
<!DOCTYPE html>
<html>
    <head>
        <title>1337Syndicate | Docs</title>
    </head>
    <body>
        <h1>Docs</h1>
    </body>
</html>
```

![Django](https://user-images.githubusercontent.com/90345801/183501566-ca893b14-3b5e-45ea-8c8c-f83afaece30f.png)

```
<!DOCTYPE html>
<html>
    <head>
        <title>1337Syndicate | About</title>
    </head>
    <body>
        <h1>About</h1>
    </body>
</html>
```

## **Membuat Views Django**

![Django](https://user-images.githubusercontent.com/90345801/183504232-2812d7e5-3cd8-4712-9659-70b4fd23e502.png)

![Django](https://user-images.githubusercontent.com/90345801/183504329-a816631b-81d3-4d58-bc4d-dcb4f0860a1a.png)

Membuat views django...

```
from django.shortcuts import render

# Create your views here.
def index(request):
    return render(request, 'index.html')

def docs(request):
    return render(request, 'docs.html')

def about(request):
    return render(request, 'about.html')
```

![Django](https://user-images.githubusercontent.com/90345801/183504380-1c03af46-02fb-4d0e-a63b-0c866003f37c.png)

![Django](https://user-images.githubusercontent.com/90345801/183504449-10ebdcc4-8735-45a2-bca6-2ef934f7754b.png)

```
from django.urls import path
from .import views

urlpatterns = [
    path('', views.index, name='index'),
    path('index', views.index, name='index'),
    path('docs', views.docs, name='docs'),
    path('about', views.about, name='about'),
]
```

![Django](https://user-images.githubusercontent.com/90345801/183504497-98eea862-5a31-45c5-a9b3-8727e1cc473d.png)

![Django](https://user-images.githubusercontent.com/90345801/183504546-407b59cb-6840-44b3-996b-37366df65c8a.png)

![Django](https://user-images.githubusercontent.com/90345801/183504595-c3062fbf-7ce2-43fd-86d8-c899877f690d.png)

![Django](https://user-images.githubusercontent.com/90345801/183504652-c26bb266-58e5-4717-b5cb-c687b43264d9.png)

![Django](https://user-images.githubusercontent.com/90345801/183504706-fca61adb-7310-473e-a661-c1ab5dca930e.png)

## **Perulangan Django**

![Django](https://user-images.githubusercontent.com/90345801/183505111-ec6b01bc-4675-481c-a2cd-1be1221364e1.png)

![Django](https://user-images.githubusercontent.com/90345801/183505148-ec180b8f-82ab-4e69-848d-979e1acfc92f.png)

```
from django.shortcuts import render

# Create your views here.
def index(request):
    return render(request, 'index.html')

def docs(request):
    docs = {
        'title': '1337Syndicate | Docs',
        'docs': [
            'React',
            'Django'
            'Git',
            'MongoDB',
        ],
    }
    return render(request, 'docs.html', docs)

def about(request):
    return render(request, 'about.html')
```

![Django](https://user-images.githubusercontent.com/90345801/183505231-d1d7ec8c-9d0a-4d82-a986-9f7351eb1521.png)

![Django](https://user-images.githubusercontent.com/90345801/183505289-cfe1c086-690c-4870-955d-aa5f78c5dc5f.png)

Perulangan django...

```
<!DOCTYPE html>
<html>
    <head>
        <title>1337Syndicate | Docs</title>
    </head>
    <body>
        <h1>Docs</h1>
        <h3>{{ title }}</h3>
        <ul>
            {% for docs_ in docs %}
            <li>{{ docs_ }}</li>
            {% endfor %}
        </ul>
    </body>
</html>
```

![Django](https://user-images.githubusercontent.com/90345801/183505351-32d8bf27-b2d7-4337-8b92-f0741d053e19.png)

![Django](https://user-images.githubusercontent.com/90345801/183505404-59430ea0-ece6-4b54-9af4-fa1972f4c2a8.png)

## **Percabangan Django**

![Django](https://user-images.githubusercontent.com/90345801/183505822-21350a36-0ca5-43e5-91b4-e5ee2d057d5a.png)

![Django](https://user-images.githubusercontent.com/90345801/183505867-8a910a73-d0b2-472c-a9c3-256cb7fe4c50.png)

Percabangan django...

```
<!DOCTYPE html>
<html>
    <head>
        <title>1337Syndicate | Docs</title>
    </head>
    <body>
        <h1>Docs</h1>
        <h3>{{ title }}</h3>
        {% if docs %}
        <ul>
            {% for docs_ in docs %}
            <li>{{ docs_ }}</li>
            {% endfor %}
        </ul>
        {% else %}
        <p>Halaman Kosong</p>
        {% endif %}
    </body>
</html>
```

![Django](https://user-images.githubusercontent.com/90345801/183505957-ed2ef041-8531-4568-87b6-ce947cab7ab6.png)

![Django](https://user-images.githubusercontent.com/90345801/183506027-f32f5b9a-215a-43f2-a148-9b0fb412f650.png)

![Django](https://user-images.githubusercontent.com/90345801/183506088-7cc0435c-a359-48c2-bcc3-64a1ad4a0d02.png)

![Django](https://user-images.githubusercontent.com/90345801/183506169-3838c572-ddb4-4af3-bbd7-d7d7be4837dd.png)

![Django](https://user-images.githubusercontent.com/90345801/183506204-68effe7c-299b-4c44-8a13-17b351527a1a.png)

## **Membuat Models Django**

![Django](https://user-images.githubusercontent.com/90345801/183506561-6261d7eb-0b46-4cb5-9da6-4a5ca829c72e.png)

![Django](https://user-images.githubusercontent.com/90345801/183506604-b7913701-7f4f-48b8-a9f1-b3fc0a2a8c72.png)

Membuat models django...

```
from django.db import models

# Create your models here.
class Docs(models.Model):
    title = models.CharField(max_length=37)
    docs = models.TextField('Docs')
    time = models.DateTimeField('Time')

    def __str__(self):
        return self.title
```

## **Register Django**

![Django](https://user-images.githubusercontent.com/90345801/183507487-405a8ca9-3c29-4e9e-8769-b29901f373c3.png)

![Django](https://user-images.githubusercontent.com/90345801/183507550-2878e7d8-f118-4f2c-a067-db751112b456.png)

Mendaftarkan models django...

```
from django.contrib import admin

# Register your models here.
from .models import Docs
admin.site.register(Docs)
```

## **Membuat Database Django**

![Django](https://user-images.githubusercontent.com/90345801/183508115-773e6580-31b6-485e-bbf4-0d56fc0716a6.png)

![Django](https://user-images.githubusercontent.com/90345801/183508184-a76db61f-e1e4-475d-87c3-f929302699a7.png)

Membuat migrasi django...

```
python manage.py makemigrations
```

Kita mengatakan ke pada django bahwa kita telah membuat beberapa perubahan di model yang telah kita buat (dalam kasus ini, kita telah membuat satu model baru) dan itu kita ingin perubahan disimpan sebagai migrasi.

![Django](https://user-images.githubusercontent.com/90345801/183508223-47c71495-bc6b-443c-9f6f-8ed5c3f26504.png)

![Django](https://user-images.githubusercontent.com/90345801/183508295-9692a2c6-dbe3-4194-819e-3e60d19a923a.png)

Menjalankan sqlmigrate untuk mengambil nama perpindahan tempat dan mengembalikan SQL.

```
python manage.py sqlmigrate DocsApp 0001
```

![Django](https://user-images.githubusercontent.com/90345801/183508351-43bbdd67-23e3-4532-afaf-1d53c6db6141.png)

![Django](https://user-images.githubusercontent.com/90345801/183508412-1de721f2-1add-4ebd-9fb2-f4beb8e72c91.png)

Menjalankan migrate... untuk mencari INSTALLED_APPS setelan dan membuat tabel database yang diperlukan dan perpindahan basisdata disertai dengan app.

```
python manage.py migrate
```

Django akan melakukan migrasi untuk membawa semua pemindahan tempat yang belum diberlakukan.

![Django](https://user-images.githubusercontent.com/90345801/183508497-b2679ed5-a777-4274-895a-0d2e392b44fe.png)

## **Create, Read, Update, Delete**

![Django](https://user-images.githubusercontent.com/90345801/183509001-7bee9a3e-04d2-4a61-9b89-4a22d7eadd68.png)

![Django](https://user-images.githubusercontent.com/90345801/183509024-a22812e9-08c0-464b-9a7e-d7e169677345.png)

![Django](https://user-images.githubusercontent.com/90345801/183509063-680f90b2-6930-40d2-a5b4-4ff4e22a9841.png)

![Django](https://user-images.githubusercontent.com/90345801/183509112-f82f9a6f-70ac-47d0-bf0c-a9b6da63e0f4.png)

![Django](https://user-images.githubusercontent.com/90345801/183509148-1cd683dd-5da3-4861-a562-2a6423193375.png)

![Django](https://user-images.githubusercontent.com/90345801/183509180-23a4be42-d180-42f3-939d-b0f7a67228c8.png)

![Django](https://user-images.githubusercontent.com/90345801/183509230-a42da06f-5655-4bba-b434-79909cc4299a.png)

![Django](https://user-images.githubusercontent.com/90345801/183509283-e20099f0-51e2-447e-b9e3-bc817153ae98.png)

Melakukan read...

```
from django.shortcuts import render

# Create your views here.
from .models import Docs
def index(request):
    return render(request, 'index.html')

def docs(request):
    docs = {
        'title': '1337Syndicate | Docs',
        'docs': Docs.objects.all()
    }
    return render(request, 'docs.html', docs)

def about(request):
    return render(request, 'about.html')
```
![Django](https://user-images.githubusercontent.com/90345801/183509319-2384e297-026b-4cb9-9889-97870eebcfcf.png)

![Django](https://user-images.githubusercontent.com/90345801/183509373-483872e5-f0dd-4f7f-adad-4262e65651fd.png)

```
<!DOCTYPE html>
<html>
    <head>
        <title>1337Syndicate | Docs</title>
    </head>
    <body>
        <h1>Docs</h1>
        <h3>{{ title }}</h3>
        {% if docs %}
        <ul>
            {% for docs_ in docs %}
            <li>{{ docs_.title }}</li>
            <p>{{ docs_.docs }}</p>
            <h3>{{ docs_.time }}</h3>
            {% endfor %}
        </ul>
        {% else %}
        <p>Halaman Kosong</p>
        {% endif %}
    </body>
</html>
```

![Django](https://user-images.githubusercontent.com/90345801/183509410-88b6f8d2-8cf9-4db2-8124-bf752c50ffb2.png)

![Django](https://user-images.githubusercontent.com/90345801/183509447-f8987119-bf18-4b47-9a12-1c48068c6c13.png)

![Django](https://user-images.githubusercontent.com/90345801/183509482-b12a7cb2-3cf2-416f-80cf-f57927ec245e.png)

![Django](https://user-images.githubusercontent.com/90345801/183509510-3e8a2551-a975-4b1b-88d2-115f4ffa552d.png)

![Django](https://user-images.githubusercontent.com/90345801/183509542-adb54702-1819-48a1-930e-5ad02cce97c2.png)

![Django](https://user-images.githubusercontent.com/90345801/183509622-894f59d0-d0ac-4c5c-bd26-1836e6042385.png)

![Django](https://user-images.githubusercontent.com/90345801/183509658-64ecaffb-a7fa-4dbf-ad88-be0b03b8d892.png)

![Django](https://user-images.githubusercontent.com/90345801/183509806-37582ac5-aed1-4b4c-aa79-b9b102b86d72.png)

![Django](https://user-images.githubusercontent.com/90345801/183509896-6496f6b9-8c55-4dc2-bbb1-31de6b7777bc.png)

![Django](https://user-images.githubusercontent.com/90345801/183509939-00ff23d7-914a-433a-b98a-673c323b6e73.png)

## **Didokumentasi oleh 1337Syndicate**

Dokumentasi merupakan cara kita untuk membantu diri kita dalam menyelesaikan suatu masalah. Misalnya ketika kita lupa bagaimana penulisan sintaks, struktur, logika dan penyelesaian masalah, maka dari itu dokumentasi berperan penting untuk membantu diri kita, ini adalah cara kita untuk membantu diri kita dalam menyelesaikan masalah.
