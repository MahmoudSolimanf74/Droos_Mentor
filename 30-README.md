# Droos · Mentor App (دروس — تطبيق المعلم)

The teacher side of a lessons platform: build class groups, hand out join codes, publish lessons and quizzes, and follow attendance.

<p align="center">
  <img src="screenshot-02.jpg" width="230" alt="Class groups" />
  <img src="screenshot-01.jpg" width="230" alt="Lessons by unit" />
  <img src="screenshot-03.jpg" width="230" alt="Dashboard" />
</p>

## Features

- Class groups, each with a join code such as `GRP-1A04C`, shared as text or as a QR code
- Lessons organised into units, with PDF attachments per lesson
- Quizzes and exams with a duration and a results view per quiz
- Dashboard: number of groups, number of students, average attendance, completed lessons
- Quick actions: add a group or private lesson, add a student, add a unit or lesson, create a quiz
- Filters for unit and lesson type
- Tabs for dashboard, lessons, groups and settings
- Full Arabic RTL interface

## Built with

| Area | Choice |
| :--- | :--- |
| Backend | Supabase (auth, database, storage) |
| State | `flutter_bloc` + `equatable` |
| Routing | `go_router` |
| Codes and QR | `qr_flutter`, `uuid` |
| Files | `file_picker` |
| Links | `app_links`, `protocol_handler` |
| UI | `google_fonts`, `intl`, `flutter_localizations` |

## The student app

Students join with the code from this app: [Droos_student](https://github.com/MahmoudSolimanf74/Droos_student).

## Run it

```bash
git clone https://github.com/MahmoudSolimanf74/Droos_Mentor.git
cd Droos_Mentor
flutter pub get
flutter run
```

You need your own Supabase project. Put its URL and anon key where the app reads its Supabase config, then create the tables the groups and lessons features use.

## Screenshots

| Lessons and quizzes | Group list |
| :---: | :---: |
| <img src="screenshot-04.jpg" width="230" /> | <img src="screenshot-02.jpg" width="230" /> |

## Contact

Mahmoud Soliman · MahmoudSolimanf74@gmail.com
