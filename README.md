SnapClass
SMART ATTEDANCE MANAGEMENT Using Face Recognition and Voice Verification

Capture attendance from a classroom photograph or voice sample, review the generated results, make corrections when necessary, and save verified attendance records with complete reporting and CSV export support.

Overview
SnapClass is a full-stack biometric attendance management platform designed to simplify attendance tracking in classrooms while reducing manual effort for educators.

Traditional attendance systems often consume valuable classroom time, require paper records, and are prone to human error. SnapClass addresses these challenges by allowing teachers to take attendance using either:

A classroom photograph processed through facial recognition
Student voice verification using spoken responses
Unlike fully automated systems that immediately store biometric results, SnapClass follows a human-in-the-loop verification model. Every attendance session must be reviewed and approved by the teacher before being saved. This approach improves reliability while keeping educators in complete control of attendance records.

The application combines modern web technologies, browser-based face recognition, lightweight voice matching, secure authentication, and persistent attendance storage into a single platform that can be self-hosted or deployed to cloud infrastructure.

QUALITY KEY FEATURES
Teacher Features
Subject Management
Teachers can create and manage multiple subjects, each with:

Unique subject code
Subject name
Section information
Enrollment roster
Attendance history
Every subject automatically receives:

A direct enrollment link
A scannable QR code
Student enrollment tracking
Attendance Through Classroom Photos
Teachers can upload one or more classroom photographs.

The system automatically:

Detects faces in the image
Generates biometric face descriptors
Compares detected faces against enrolled students
Produces an attendance preview report
The report displays:

Detected student identities
Match confidence scores
Present and absent students
Faces that do not match any enrolled student
Before anything is saved, the teacher can:

Mark students present
Mark students absent
Correct misidentified faces
Reject the entire session
Only teacher-approved attendance data is stored.

ATTENDANCE THROUGH VOICE RECOGNITION 
For environments where a photo is unavailable or impractical, teachers may use voice-based attendance.

Each student records a short voice sample during enrollment.

During attendance:

The student is prompted to speak a phrase such as:
"I am present"

Audio is processed on the server
Voice features are extracted
The recording is compared with the student's enrolled voiceprint
A similarity score is generated
The teacher reviews the result before confirming attendance.

Attendance Reports
TEACHER ALSO HAVE THE COMPLETE ACCESS TO :

Historical attendance sessions
Per-subject attendance records
Detailed attendance summaries
CSV exports for external reporting
Attendance statistics and percentages
Student Features
Secure Account Creation
Students can:

Create an account
Authenticate with a username and password
Join subjects securely
All passwords are stored as bcrypt hashes.

Subject Enrollment
Students can join a subject using:

Subject code
Direct join link
QR code scanning
Enrollment is instant and automatically linked to the subject roster.

Biometric Enrollment
To participate in automated attendance, students perform a one-time enrollment process.

Face Enrollment
Students:

Open their webcam
Capture a face image
Generate a facial descriptor locally in the browser
Only the descriptor is stored.

The actual image is never uploaded.

Voice Enrollment
Students:

Record a short voice sample
Submit the recording
Generate a voiceprint on the server
The raw audio recording is discarded after processing.

Students may re-enroll at any time if their appearance changes or a better voice sample is desired.

ATTENDANCE FUTURE
EACH STUDENT receives a personalized dashboard showing:

Enrolled subjects
Total classes conducted
Classes attended
Attendance percentage
Attendance history
How Attendance Works
Photo Attendance Workflow


Class Photo
      │
      ▼
 Face Detection
      │
      ▼
 Descriptor Generation
      │
      ▼
 Student Matching
      │
      ▼
 Teacher Review
      │
      ▼
 Confirm / Edit
      │
      ▼
 Save Attendance Session
Voice Attendance Workflow


Student Recording
       │
       ▼
 Audio Processing
       │
       ▼
 MFCC Feature Extraction
       │
       ▼
 Voiceprint Creation
       │
       ▼
 Similarity Comparison
       │
       ▼
 Teacher Review
       │
       ▼
 Attendance Saved
WHY SNAPCLASS USES A REVIEW STEP
Many biometric attendance systems automatically mark students present based solely on algorithmic output.

SnapClass intentionally avoids this approach.

Biometric systems can be affected by:

Poor lighting
Camera angle
Background noise
Low-quality microphones
Facial obstructions
Similar voice characteristics
To reduce the impact of these issues:

✅ Detection results are shown before saving

✅ Match scores are displayed

✅ Teachers can edit attendance manually

✅ Nothing is stored until explicitly confirmed

This design prioritizes practical classroom use over fully autonomous decision-making.

Architecture Overview


               ┌───────────────────┐
               │ React Frontend    │
               │ TypeScript        │
               └─────────┬─────────┘
                         │
                         ▼
               ┌───────────────────┐
               │ Express API       │
               │ Node.js Server    │
               └─────────┬─────────┘
                         │
         ┌───────────────┼───────────────┐
         ▼                               ▼
 ┌───────────────┐             ┌────────────────┐
 │ SQLite        │             │ Biometrics     │
 │ Database      │             │ Processing     │
 └───────────────┘             └────────────────┘
                                       │
                    ┌──────────────────┴──────────────────┐
                    ▼                                     ▼
            Face Recognition                  Voice Matching
          (@vladmandic/face-api)             (FFmpeg + Meyda)
Design Goals
SnapClass was built with the following objectives:

MINIMIZE CLASSROOM ATTENDANCE OVERHEAD
Avoid expensive cloud biometric services
Preserve student privacy where possible
Keep deployment simple
Remain self-hostable
Operate entirely with open-source technologies
Give teachers final authority over attendance records
Provide transparent and explainable biometric results
This expanded introduction makes the project feel significantly more professional, research-oriented, and production-ready while helping recruiters, professors, and GitHub visitors immediately understand the value and architecture of the system.
