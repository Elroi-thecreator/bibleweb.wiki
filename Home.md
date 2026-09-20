# BibleWeb

BibleWeb is a bilingual Bible reading and study application designed for reading, listening to, studying, and tracking Scripture in **English and Tamil**.

The application provides a responsive reading experience for desktop and mobile devices, with support for reading plans, bookmarks, highlights, progress tracking, audio playback, presentation mode, cloud synchronization, and installation as a Progressive Web App.

## Quick Links

- [Bible Reader](#bible-reader)
- [Bilingual Reading](#bilingual-reading)
- [Bible Search](#bible-search)
- [Bookmarks and Highlights](#bookmarks-and-highlights)
- [Reading Progress](#reading-progress)
- [Custom Reading Plans](#custom-reading-plans)
- [Audio Scripture](#audio-scripture)
- [Presenter Mode](#presenter-mode)
- [Themes and Display Settings](#themes-and-display-settings)
- [Cloud Sync and Account Access](#cloud-sync-and-account-access)
- [Daily Reminders](#daily-reminders)
- [Progress Backup and Restore](#progress-backup-and-restore)
- [Progressive Web App](#progressive-web-app)
- [Mobile and Accessibility Support](#mobile-and-accessibility-support)

---

## Overview

BibleWeb allows users to explore the complete Bible using a clean, responsive interface. The application supports all **66 books** of Scripture:

- **39 books** in the Old Testament
- **27 books** in the New Testament
- **1,189 chapters** in total

The app is especially designed for users who want to compare Tamil and English Scripture while reading, studying, memorizing, or following a structured reading plan.

---

## Bible Reader

The Bible Reader is the primary feature of the application.

Users can:

- Select any Bible book
- Select a chapter
- Move to the previous or next chapter
- Open a complete chapter list
- Jump directly to another book
- Continue reading from a selected location
- Mark chapters as completed
- Read verses individually
- Copy verse content
- Bookmark verses
- Highlight verses
- Listen to Scripture audio

Each verse displays its book, chapter, and verse reference. Verse-level controls appear when the user interacts with or hovers over a verse.

### Navigation

The reader provides several ways to navigate:

1. **Book selector**  
   Opens a list of Bible books with English and Tamil names.

2. **Chapter selector**  
   Allows users to jump directly to any chapter in the current book.

3. **Chapter grid**  
   Displays all chapters in a compact grid for quick access.

4. **Previous and next controls**  
   Allows continuous movement through a book.

5. **Continue reading**  
   Progress pages and reading plans can link users directly to their next unread chapter.

Reader routes use the following format:

```text
/read/<book-id>/<chapter>?mode=<language>
```

---

## Bilingual Reading

BibleWeb supports three reading modes.

### Parallel Mode

Parallel mode displays English and Tamil Scripture side by side on larger screens. On smaller screens, the two languages are displayed vertically.

This mode is useful for:

- Comparing translations
- Learning Tamil or English
- Bible study
- Translation reference
- Family or group reading

### Tamil Mode

Tamil mode displays only the Tamil Scripture text. It uses a Tamil-optimized serif font and increased line spacing for readability.

### English Mode

English mode displays only the English Scripture text using a serif reading font.

### Changing Reading Language

The language mode can be changed from the reader's **View** menu without leaving the current chapter. The selected mode is preserved when navigating to other chapters.

---

## Bible Search

The search feature allows users to search Bible content using words or phrases.

Search results include:

- English book name
- Tamil book name
- Chapter and verse reference
- English verse text
- Tamil verse text
- A link to open the verse's chapter

Example searches include:

```text
love
faith
ஆண்டவர்
மீட்பு
```

Search results are presented in a bilingual format so users can compare the matching verse in both languages.

---

## Bookmarks and Highlights

### Bookmarks

Users can save individual verses by selecting the star icon next to a verse.

A bookmark stores:

- English book name
- Tamil book name
- Chapter number
- Verse number
- English verse text
- Tamil verse text
- Date saved

The **Bookmarks & Highlights** page provides:

- A list of saved verses
- Direct links back to the original verse
- Individual bookmark removal
- A clear-all option
- Backup and restore tools

### Highlights

Verses can be highlighted using three available colors:

- Yellow
- Green
- Rose

Highlights are useful for categorizing verses such as:

- Important teachings
- Personal encouragement
- Prayer references
- Verses to memorize
- Study notes or themes

Highlights are saved in the browser and restored when the same user returns to the application.

---

## Reading Progress

The Reading Progress dashboard records which chapters the user has completed.

The dashboard includes:

### Overall Bible Progress

Displays:

- Percentage of the Bible completed
- Number of chapters read
- Number of chapters remaining
- A visual progress bar

### Old Testament Progress

Tracks the 39 Old Testament books separately.

The dashboard shows:

- Old Testament percentage
- Chapters read
- Chapters remaining
- Book-level progress

### New Testament Progress

Tracks the 27 New Testament books separately.

The dashboard shows:

- New Testament percentage
- Chapters read
- Chapters remaining
- Book-level progress

### Book-Level Progress

Each Bible book displays:

- Completion percentage
- Number of completed chapters
- A progress bar
- A chapter selection dialog

Completed chapters are visually distinguished from unread chapters.

### Reading Streak

BibleWeb calculates a reading streak based on the user's reading activity. The current streak is displayed at the top of the progress dashboard.

### Estimated Completion Dates

The dashboard estimates when the user may finish the remaining Bible chapters at different reading speeds:

- One chapter per day
- Three chapters per day
- Four chapters per day

### Reset Progress

Users can reset all locally stored reading progress. This action should be used carefully because it removes the stored completion records from the current browser.

---

## Custom Reading Plans

Users can create multiple custom reading plans at the same time.

Examples include:

- Read the New Testament in 90 days
- Read the entire Bible in one year
- Read the four Gospels
- Read Psalms and Proverbs
- Create a personal devotional plan

### Available Reading Scopes

The application includes predefined scopes:

| Scope | Chapters |
|---|---:|
| Entire Bible | 1,189 |
| New Testament | 260 |
| Four Gospels | 89 |
| Psalms and Proverbs | 181 |

### Plan Configuration

When creating a plan, users can configure:

- Plan name
- Reading scope
- Start date
- Target end date
- Chapters per day
- Daily reminder time

The application automatically calculates:

- Required daily pace
- Expected duration
- Estimated completion date

Users can calculate the plan either by:

1. Selecting a target completion date, or
2. Selecting a daily chapter pace.

### Plan Progress

Each plan maintains separate progress. A plan card displays:

- Plan name
- Reading scope
- Start and end dates
- Daily chapter target
- Completed chapters
- Completion percentage
- Expected progress by today
- Whether the user is on track
- Estimated completion date
- A progress bar

### Plan Navigation

Each plan provides a **Next Chapter** link that opens the first unread chapter in that plan.

When reading through a plan, chapter completion is associated with the active plan rather than only the user's general reading history.

### Recalculating a Plan

If the user falls behind or gets ahead, the plan pace can be recalculated based on:

- Remaining chapters
- Remaining days
- Original target end date

### Calendar Export

Reading plans can be exported as an `.ics` calendar file. The calendar event includes:

- Plan name
- Daily reading pace
- Start date
- End date
- Daily reminder time
- A recurring daily schedule

The exported file can be imported into compatible calendar applications.

---

## Audio Scripture

BibleWeb provides audio playback for Scripture.

Users can:

- Play the current chapter
- Pause playback
- Resume playback
- Stop playback
- Move to the previous verse
- Move to the next verse
- Start playback from a selected verse
- Select Tamil audio
- Select English audio
- Adjust playback speed

Available playback speeds include:

- 0.75x
- 1.0x
- 1.25x
- 1.5x

The audio player displays the current book, chapter, and verse. A persistent audio dock remains available while reading.

### Continuous Playback

Users can enable autoplay to continue to the next chapter after the current chapter finishes.

When audio playback finishes, the chapter can also be marked as read automatically.

Audio functionality uses the application's audio player and server-side text-to-speech support.

---

## Presenter Mode

Presenter Mode is designed for churches, Bible studies, classrooms, and group meetings.

It displays one verse at a time using a large, high-contrast layout.

Presenter Mode includes:

- English and Tamil text together
- Large presentation typography
- Current verse reference
- Verse counter
- Previous and next controls
- Fullscreen mode
- Black screen mode
- White screen mode
- Keyboard navigation

### Keyboard Controls

| Key | Action |
|---|---|
| Right Arrow | Next verse |
| Space | Next verse |
| Page Down | Next verse |
| Left Arrow | Previous verse |
| Page Up | Previous verse |
| F | Toggle fullscreen |
| B | Toggle black screen |
| W | Toggle white screen |
| Escape | Exit black or white screen mode |

Presenter Mode can be opened from the reader's **View** menu.

---

## Themes and Display Settings

BibleWeb includes display settings for comfortable reading.

### Light Theme

The standard light theme uses a bright background and dark text.

### Sepia Theme

The sepia theme uses warm paper-like colors. It is intended to resemble a printed book and reduce visual harshness during extended reading.

### Dark Theme

The dark theme uses a dark background and light text. It is useful for nighttime reading and low-light environments.

### Text Size

Users can increase, decrease, or reset the reader text size using:

- **A-** to decrease text size
- **Reset** to restore the default size
- **A+** to increase text size

Theme and text-size preferences are stored locally and restored automatically on future visits.

---

## Focus Mode

The reader includes a distraction-free focus mode called **Zen Mode**.

When enabled:

- The global site header is hidden
- Reader controls are minimized
- More space is dedicated to Scripture text
- The user can concentrate on reading without extra navigation elements

Focus Mode can be enabled from the reader's **View** menu.

---

## Cloud Sync and Account Access

BibleWeb supports optional cloud synchronization.

Users can sign in using a passwordless email link. After signing in, reading data can be synchronized between supported devices.

Cloud synchronization may include:

- Reading progress
- Reading streak information
- Bookmarks
- Highlights
- Custom reading plans
- User preferences

### Signing In

1. Open **Settings**.
2. Select **Sign In with Email**.
3. Enter an email address.
4. Open the sign-in link sent to the email address.
5. Return to the application after authentication.

### Sync Controls

Signed-in users can:

- View their connected email address
- Manually sync data
- Sign out

Users who do not sign in can still use the application locally in their browser.

---

## Daily Reminders

BibleWeb supports daily reading reminders.

Users can enable browser push notifications from the Settings panel. The reminder feature is intended to help users maintain a regular reading habit.

Reminder settings include:

- Enable or disable notifications
- Daily reminder time
- Reading plan reminder support

Browser notification permissions must be granted for push reminders to work.

---

## Progress Backup and Restore

BibleWeb allows users to export and restore their personal reading data.

### Export Backup

The export function creates a backup file containing locally stored user data, such as:

- Reading progress
- Bookmarks
- Highlights
- Reading plans
- Related preferences

### Restore Backup

Users can restore a previously exported JSON backup file.

To restore data:

1. Open the Progress or Bookmarks page.
2. Select **Restore**.
3. Choose a previously exported JSON file.
4. Confirm or review the restored data.

### Recommended Use

Backups are useful when:

- Clearing browser storage
- Moving to another browser
- Changing devices
- Testing new application versions
- Keeping an offline copy of personal study data

---

## Progressive Web App

BibleWeb can be installed as an app on compatible devices.

The Progressive Web App features include:

- Installable application experience
- Home-screen access
- Application manifest
- Service worker registration
- Standalone display mode
- Mobile-friendly layout
- Cached application resources where supported

### Installing on Android or Desktop

1. Open BibleWeb in a supported browser.
2. Open **Settings**.
3. Select **Install as App** when available.
4. Confirm the installation.

Alternatively, use the browser menu and select **Add to Home screen** or **Install app**.

### Installing on iPhone or iPad

1. Open BibleWeb in Safari.
2. Tap the **Share** button.
3. Select **Add to Home Screen**.
4. Confirm the installation.

---

## Mobile and Accessibility Support

The application is designed to work across different screen sizes.

Responsive behavior includes:

- Mobile-friendly navigation
- Responsive verse layouts
- Touch-friendly controls
- Compact chapter selectors
- Responsive presenter mode
- Adjustable text size
- High-contrast dark mode
- Tamil-specific typography
- Reduced interface clutter during reading

The bilingual reader automatically changes from a side-by-side layout on larger screens to a stacked layout on smaller screens.

---

## Data Storage

BibleWeb uses a combination of local and cloud-based storage.

### Local Browser Storage

Unauthenticated users can use browser storage for:

- Reading progress
- Bookmarks
- Highlights
- Reading plans
- Themes
- Text-size preferences

Local data is specific to the browser and device where it was created.

### Cloud Storage

Authenticated users can synchronize supported data through the configured cloud account service.

For reliable access across devices, users should sign in and synchronize their data.

---

## Technology Stack

BibleWeb uses the following primary technologies:

- **HTML and Jinja templates** for page structure
- **JavaScript** for interactive features and local data management
- **Python** for server-side application logic
- **FastAPI** for the web application server
- **Uvicorn** for application serving
- **SQLite** for Bible data storage
- **gTTS** for text-to-speech audio generation
- **Supabase** for optional authentication and cloud synchronization
- **Service workers** for Progressive Web App support
- **Tailwind CSS** for responsive styling

---

## Deployment

The application includes a Render deployment configuration.

The configured deployment uses:

- Python runtime
- Python 3.11.9
- Uvicorn
- Automatic deployment
- A SQLite Bible database
- The `DATABASE_PATH` environment variable

The application start command is:

```bash
uvicorn app.main:app --host 0.0.0.0 --port $PORT --workers 1
```

---

## Contributing

Contributions are welcome.

Recommended contribution workflow:

1. Create a feature branch.
2. Make focused changes.
3. Test the feature locally.
4. Verify English and Tamil layouts.
5. Test both mobile and desktop views.
6. Confirm that reading progress and bookmarks continue to work.
7. Commit the changes with a descriptive message.
8. Open a pull request.

When adding a new feature, update this wiki so users and contributors can understand how it works.

---

## Repository

Source code is available at:

https://github.com/Elroi-thecreator/bibleweb