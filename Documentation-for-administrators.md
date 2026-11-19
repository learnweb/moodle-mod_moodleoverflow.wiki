This page explains everything Moodleoverflow can do, how each feature can be adjusted, and what happens when a setting
is changed. It is written for site administrators and for teachers who want to know their forum in detail.

**Contents**

1. [How Moodleoverflow is organised](#1-how-moodleoverflow-is-organised)
2. [Writing, editing and deleting posts](#2-writing-editing-and-deleting-posts)
3. [Votes, marks and the order of answers](#3-votes-marks-and-the-order-of-answers)
4. [Reputation](#4-reputation)
5. [Grading](#5-grading)
6. [User statistics](#6-user-statistics)
7. [Anonymous mode](#7-anonymous-mode)
8. [Review (moderated forums)](#8-review-moderated-forums)
9. [Limited answer mode](#9-limited-answer-mode)
10. [Subscriptions and notifications](#10-subscriptions-and-notifications)
11. [Read tracking](#11-read-tracking)
12. [Moving discussions](#12-moving-discussions)
13. [Exporting posts](#13-exporting-posts)
14. [Where users find Moodleoverflow outside the forum](#14-where-users-find-moodleoverflow-outside-the-forum)
15. [Privacy, backup and search](#15-privacy-backup-and-search)
16. [Roles and capabilities](#16-roles-and-capabilities)
17. [Reference: all site settings](#17-reference-all-site-settings)
18. [Reference: all activity settings](#18-reference-all-activity-settings)
19. [Reference: scheduled tasks](#19-reference-scheduled-tasks)

---

## 1. How Moodleoverflow is organised

A Moodleoverflow is an activity in a course, like a Moodle forum. It is made for questions and answers:

- A **discussion** starts with a **question**.
- Other participants write **answers** to the question.
- Below each answer, participants can write **comments**, for example to ask for details. A reply to a comment is shown
  as a further comment of the same answer.

Unlike a classic forum, the answers are not shown in the order they were written. The best answers move to the top
(see [section 3](#3-votes-marks-and-the-order-of-answers)). The list of discussions shows the newest discussion first.

### Two levels of settings

Moodleoverflow is adjusted on two levels:

- **Site settings** (_Site administration > Plugins > Activity modules > Moodleoverflow_) are set by the administrator
  and apply to the whole site. They switch features on or off, set defaults and set the limits for teachers.
- **Activity settings** are set by teachers for each Moodleoverflow (_Edit settings_ of the activity). They decide how a
  single forum works.

Many features have a switch on both levels: the site setting decides whether teachers may use a feature at all, the
activity setting decides whether a forum uses it. Each section below lists both.

The activity settings only show what matters for the current choices: settings that depend on another one are hidden
while it is off, for example the reputation details while ratings are off, the grade details until a maximum grade is
set, and the attachment size while no attachments are allowed. Hidden settings keep their values.

### Typical uses (presets)

When a teacher creates a Moodleoverflow, the setting _Typical use_ at the top of the activity settings fills in the
settings for a common purpose and explains what it is for:

| Typical use | Anonymous | Review | Ratings and reputation |
|---|---|---|---|
| _Questions about the lecture_ | No | Nothing | ratings and reputation, cross module reputation |
| _Anonymous questions_ | Only questioners | Nothing | ratings and reputation |
| _Anonymous feedback_ | Questioners and answerers | Nothing | ratings without reputation |
| _Moderated forum_ | No | Questions and answers | ratings and reputation, cross module reputation |

A typical use only fills in the form: every setting can still be changed before saving, and the choice itself is not
saved. Settings the site does not allow (for example anonymity without _Allow anonymous_) are left out. The choice is
offered as long as the forum has no discussion, so a teacher can switch to another typical use until the forum is in
use.

### Single discussion

- **Activity setting** _Single discussion_, default off: the forum has only one discussion. A teacher who can manage
  the activity (an editing teacher by default) asks the question, and everybody answers, comments and votes on it as in
  every Moodleoverflow. Opening the forum leads directly to this discussion; above it are the description, the rules
  (the note _Single discussion_ tells the participants) and buttons for the review (for reviewers), the subscription,
  read tracking and user statistics instead of the menu _Forum actions_. Until the question is asked, the forum shows an
  empty page with _Add a new discussion topic_ for teachers.

Students cannot start a discussion in such a forum. Once the discussion exists, nobody can start another one, not even
a teacher. The question can be edited and deleted like every question; after it is deleted, the forum is empty and a
teacher can ask a new one. The setting can be switched on as long as the forum has at most one discussion; switched off,
the forum becomes a normal one that keeps its discussion.

A single discussion forum can replace a page that students should comment on, or be one step of a series of
discussions.

### Activity completion

- **Activity setting** _Write posts (questions, answers or comments)_ in _Completion conditions_, with automatic
  completion: a participant completes the forum after writing at least this many posts. Questions, answers and comments
  count alike. A post that waits for its review counts once it is approved; a deleted post no longer counts. When a
  discussion is moved, the completion of its authors is updated in both forums.

With Moodle's access restrictions (_Activity completion_ of the previous forum), a series of single discussion forums
opens one step after the other.

### Who can do what

What a user may do depends on their role in the course. The default roles work like this:

- **Students** ask questions, answer, comment, vote and attach files.
- **Non-editing teachers** can additionally edit and delete any post, mark solutions, review posts, move discussions
  and see the ratings of all users.
- **Editing teachers** can do everything a non-editing teacher can, and they create and set up the activity.

The details are in [section 16](#16-roles-and-capabilities).

### The forum page

The page of a forum shows the description of the activity in a frame and below it a short note on the rules of the
forum, as far as they apply: _Anonymous questions_ or _Anonymous forum_ (users who always post with their name read "You post with your name
here."; see [section 7](#7-anonymous-mode)),
_Moderated questions_ or _Moderated forum_ (see [section 8](#8-review-moderated-forums)), _Limited posts_ with the
number of questions and answers per participant (see [section 2](#number-of-posts)) and _Limited answers_ with the
dates of the answer window (see [section 9](#9-limited-answer-mode)). Below the note, a participant who has reached a
post limit sees a warning until when (see [section 2](#number-of-posts)).

Below follows a box with the actions, and below it the list of discussions, newest first (the number per
page is set in [section 2](#discussions-per-page)). The box contains:

- _Add a new discussion topic_, and for reviewers _Review needed_ when posts wait for their review (see
  [section 8](#8-review-moderated-forums)).
- The menu _Forum actions_ (three dots) with _Mark all as read_ when there are unread posts (see
  [section 11](#11-read-tracking)), _Subscribe to forum_ / _Unsubscribe from forum_ (see
  [section 10](#10-subscriptions-and-notifications)), _Track unread posts_ / _Don't track unread posts_ when the
  forum allows it (see [section 11](#11-read-tracking)) and _User statistics_ for teachers (see
  [section 6](#6-user-statistics)).
- A search box _Search this forum_, as soon as the forum has a discussion.

The search does not need Moodle's global search. The list then only shows the discussions whose title or posts contain
all the entered words; upper and lower case do not matter, and parts of words count too ("loop" finds "loops"). Only
posts the user may see count, and author names are not searched, so anonymous authors stay hidden. New posts are found
at once. A link below the box shows all discussions again. A discussion opened from the search highlights the searched
words in its title and posts; _Remove highlighting_ above the posts shows it without.

Hovering over the entries of the menu shows a short explanation of what they do, for example _Enable notifications on
new posts in this forum_.

Each discussion in the list shows its title with the number of unread posts (a badge such as _3 unread_ that leads to the
first unread post) and a small bell when the user is subscribed to the discussion, and below it the questioner, the marks, the votes of the question, the number of answers and comments, for reviewers the posts waiting
for review, and the last post. Voting happens on the page of the discussion. The menu of a discussion (_More_, three dots) holds _Mark as read_, _Subscribe
to this discussion_ / _Unsubscribe from this discussion_, for teachers _Move discussion_ (see
[section 12](#12-moving-discussions)) and, for users who may delete the question, _Delete discussion_ (see
[section 2](#deleting)); deleting asks for a confirmation first.

---

## 2. Writing, editing and deleting posts

### Writing answers and comments

On the page of a discussion, _Reply_ below a post opens a small text field right below it, so the question stays in
view while writing: below the question it writes an answer, below an answer or a comment it writes a comment (the
tooltip of _Reply_ says which). Only one such field is open at a time. It takes plain text: line breaks are kept,
formatting is not possible. _Ctrl+Enter_ (_Cmd+Enter_ on a Mac) posts, _Esc_ cancels. Editing and deleting are the
pencil and the bin icon next to _Reply_; the link icon copies the link to the post, for example to point to one answer
in an announcement.

Every post shows its author in one line: picture, name, reputation and date (the exact time as tooltip). Answers and
comments of the questioner carry the label _Questioner_. Attached images are shown as thumbnails below the text, a
click opens the full image; other attachments are links with the icon of their file type. Images inserted into the
message in the editor stay where the author put them.

For formatting, images or attachments, _Advanced_ opens the full editor on a separate page and takes the text that was
already typed along. New questions and edits always use the full editor.

Below the posts, links lead to the previous (older) and the next (newer) discussion of the forum.

### Editing time

Users can edit their own posts for a limited time after writing them. By default this is **one hour**. After that, a
post can only be changed by a teacher.

- **Site setting** _Maximum amount of time during which a post can be edited by its owner (sec)_, default `3600`
  (one hour). The value is given in seconds.

The same time window applies to deleting: users can delete their own post within the editing time, and only as long as
nobody has replied to it yet. Teachers can edit and delete any post at any time.

**Good to know:** notifications about a new post are only sent once the editing time is over, so that subscribers
receive the final version of the post. A longer editing time therefore also means that notifications arrive later (see
[section 10](#10-subscriptions-and-notifications)).

In a moderated forum (see [section 8](#8-review-moderated-forums)), a post can no longer be edited by its author once a
teacher has approved it, even if the editing time is not over yet.

### Deleting

- Deleting a **question** deletes the whole discussion with all answers and comments.
- Deleting an **answer** also deletes its comments.

### Length of posts

Teachers can require a minimum and a maximum number of words per post, for example to ask for well explained questions
or for short comments.

- **Activity setting** _Words per post_: a minimum and a maximum in one row, default `0` (no limit). The maximum must
  be `0` or at least the minimum.

The limits apply to every post in the same way: questions, answers and comments, when they are written and when their
authors edit them. A post outside the limits cannot be saved; the user sees how many words the post has and what is
allowed. Under the editor, the limits are shown before posting, and the small reply form below a post counts the
words while typing. HTML formatting does not count, paragraphs and line breaks separate words.

A teacher who edits someone else's post is not limited, so a correction never fails because of the length. Posts that
were written before the limits were set stay as they are, but their authors can only save an edit within the limits.

### Number of posts

Teachers can limit how many posts each participant writes, for example to keep a large course manageable or to make
students think before they post.

- **Activity setting** _Posts per participant_: a number of questions and a number of answers and comments, each
  default `0` (no limit), _per day_ (default), _per week_ or _in total_.

The period is rolling: _per day_ means within the last 24 hours, not since midnight. Answers and comments count
together. Posts that wait for their review count, deleted and rejected posts do not; editing a post never counts.
Teachers are not limited (capability _Write posts beyond the post limits_, see [section 16](#16-roles-and-capabilities)).

The rules note of the forum tells everybody the limits, e.g. _each participant can write 1 question and 3 answers or
comments per day_. A participant who has reached a limit sees _Add a new discussion topic_ greyed out or no longer
sees _Reply_, and a warning above the discussions says when the next question or answer is possible, or that none is possible any more
when the limit counts in total. If a teacher lowers a limit, posts already written stay; the participant can post again
once fewer posts than the new limit are within the period.

### Attachments

Users can attach files to their posts.

- **Site setting** _Maximum attachment size_, default `500 KB`: the size that new Moodleoverflows get by default.
- **Site setting** _Maximum number of attachments_, default `9`: the number of files per post that new Moodleoverflows
  get by default.
- **Activity settings** _Maximum number of attachments_ and _Maximum attachment size_ set the limits for one forum. A
  number of `0` allows no attachments; the size is then hidden. The size can also be set to _Uploads are not allowed_,
  which has the same effect. The size can never exceed the upload limits of the site and the course.

Changing the site settings only changes the defaults for Moodleoverflows created afterwards. Existing forums keep their
own values.

### Discussions per page

- **Site setting** _Discussions per page_, default `10`: how many discussions the list of a forum shows on one page.

---

## 3. Votes, marks and the order of answers

### Votes

Participants can vote posts **up** (helpful, correct) or **down** (wrong, unhelpful). Each user has one vote per post.
Users cannot vote for their own posts, and posts that still wait for a review cannot be voted.

- **Site setting** _Allow rating changes_, default on: users can change or take back their vote. If switched off, a
  vote is final as soon as it is given.

### Marks: helpful and solution

Two marks highlight particularly good answers and comments:

- **Helpful** (orange): the user who asked the question can mark answers and comments as helpful. They cannot mark
  their own posts.
- **Solution** (green): teachers can mark answers and comments as the solution. Students can never mark solutions.

The marks are shown below the votes of a post. Who may set a mark sees it there as a switch: pale while it is not set,
coloured when it is; the tooltip says what a click does. Comments can be marked like answers, for example when a
comment corrects an answer and gives the right one. The
question itself cannot be marked. By default, a discussion has at most one helpful post and one solution: a new mark
moves the old one.

- **Activity setting** _Multiple marks?_, default off: if switched on, several posts in a discussion can be marked as
  helpful or as solution.

### The order of answers

The answers of a discussion are sorted like this:

1. Answers that are marked as **both** helpful and solution.
2. Answers with the **preferred mark** (see below).
3. Answers with the other mark.
4. All other answers.

A mark on a comment counts for its answer: the answer moves up with its comments as if it had the mark itself.
Within each group, answers with more upvotes than downvotes come first. If they are equal, the older answer comes
first. Comments always stay below their answer, oldest first, also a marked comment.

- **Activity setting** _Display first_, default _Helpful_: decides which mark is preferred. With _Helpful_, the
  answer the questioner liked comes first; with _Solution_, the teacher's solution comes first.

### Switching ratings off

- **Site setting** _Allow teachers to disable rating and reputation_, default on: teachers get the two activity
  settings below.
- **Activity setting** _Allow post ratings?_, default yes: if set to no, nobody can vote in this forum, and reputation
  is switched off as well. The reputation settings are then hidden. Marks (helpful, solution) still work.

**What happens when the site setting is changed:** if the administrator switches it off, ratings and reputation are
active again in **all** forums, including those where a teacher had switched them off. If it is switched on again, the
choices of the teachers apply again.

---

## 4. Reputation

Reputation is a score that shows how much a user has contributed. It is shown next to the author's name in each post.
Users collect points when their posts receive votes or marks, and when they vote themselves.

### How many points

The administrator decides how many points each action is worth:

| Site setting | Default | Who gets the points |
|---|---|---|
| _Reputation: Vote._ | `1` | the user who votes (up or down) |
| _Reputation: Upvote_ | `5` | the author of the upvoted post |
| _Reputation: Downvote_ | `-5` | the author of the downvoted post |
| _Reputation: Helpful_ | `15` | the author of the answer marked as helpful |
| _Reputation: Solution_ | `30` | the author of the answer marked as solution |

Marking a post gives no points to the person who marks it. Votes on one's own posts are not possible, so they never
count.

**What happens when the points are changed:** reputation is always calculated from the current values. As soon as a
value is saved, all reputations on the site change accordingly, including those from the past. If forums are graded
(see [section 5](#5-grading)), all grades on the site are recalculated at the moment of saving.

### Activity settings

- _Allow user reputation?_, default yes: shows or hides reputation in this forum. This setting only appears if the site
  allows teachers to disable ratings (see [section 3](#switching-ratings-off)), and only while ratings are on.
- _Cross module reputation?_, default yes: if yes, the reputation shown is the sum of all Moodleoverflows in the
  course that also have this setting on. If no, only this forum counts, and it does not add to the sum of the other
  forums. In anonymous forums this setting is not available and always off. Grades are not affected: they always use
  the reputation of their own forum (see [section 5](#5-grading)). Students may therefore see a higher reputation next
  to their name than their grade suggests.
- _Allow negative reputation?_, default yes: if no, reputation stops at zero and cannot become negative.

_Cross module reputation?_ and _Allow negative reputation?_ are hidden while ratings or reputation are switched off.

### Reputation and anonymity

In an anonymous forum (see [section 7](#7-anonymous-mode)), votes and marks on posts of hidden authors do not count
towards the author's reputation. Otherwise a changing score could reveal who wrote a post. Votes a user gives still
count. Authors who post with their name (see [section 7](#posting-with-name-in-anonymous-forums)) receive reputation
as in a normal forum. Reputation is only shown next to authors whose name may be shown.

---

## 5. Grading

A Moodleoverflow can send grades to the gradebook. The grade is based on the reputation a user collected **in this
forum**.

- **Activity setting** _Maximum grade_: the highest grade possible.
- **Activity setting** _Scale factor_: the reputation is divided by this number to get the grade. If the result is
  higher than the maximum grade, the user gets the maximum grade.
- **Activity settings** _Grade to pass_ and _Grade category_: as in other Moodle activities. The grade to pass cannot
  be higher than the maximum grade.

The forum is only graded if both _Maximum grade_ and _Scale factor_ are set and higher than 0. The completion condition
_Receive a grade_ is only available then. The other grade settings are hidden until a maximum grade is set.

**Example:** with a scale factor of `10` and a maximum grade of `100`, a user with 250 reputation gets the grade 25,
and a user with 1,200 reputation gets 100.

Grades are updated automatically whenever a vote or a mark changes. If the administrator changes the reputation points
(see [section 4](#how-many-points)), all grades of the site are recalculated.

---

## 6. User statistics

Teachers can open a page that shows how active the participants of the course are. The button _User statistics_
appears on the page of the forum.

The page lists every **participant** of the forum: users with an active enrolment who can see the forum (users whose
enrolment is suspended, or who cannot open the forum because of its access restrictions, are not listed). For each
participant it shows, once for **this forum** and once for the **whole course**:

- **activity**: each published post (question, answer or comment) and each vote or mark given counts one point. Posts
  that still wait for their review do not count.
- **reputation** (see [section 4](#4-reputation)). The reputation of the whole course is the one shown next to the
  posts: it adds up the forums that share their reputation (_Cross module reputation?_).
- received **upvotes** and **downvotes**.

The numbers of the whole course only include the forums of the course whose statistics the user may see.

In anonymous forums, posts of hidden authors and marks set by hidden authors are not counted, and neither are the votes
hidden authors received, so that the page does not reveal who wrote a post. Votes always count for the voter, because
voters are never shown.

On Moodle 5.3 and later the page also has:

- a **chart** of the posts and votes per day or per week;
- a **search** by name, and the table can be sorted by every column;
- next to each name a link to all **posts of the participant** (see
  [section 14](#14-where-users-find-moodleoverflow-outside-the-forum)).

A switch chooses between _This forum_ and _Whole course_ for the chart. On large screens the table shows the numbers of
both, on small screens the switch also chooses the columns of the table. Older Moodle versions show a simpler table with
the same numbers, without chart and search, which is no longer developed further.

The statistics are only available if:

- **Site setting** _Show cumulative user statistics_ is on (default on for new sites; sites that existed before keep
  their value, which was off by default), and
- the user may see the ratings of all users (by default teachers and managers, see
  [section 16](#16-roles-and-capabilities)).

---

## 7. Anonymous mode

In an anonymous forum, the names of the authors are hidden. This can help to encourage students to ask
questions and be more active in forums.

### Levels

- **Activity setting** _Anonymous_, default _No_:
  - _No_: everybody is shown with their name.
  - _Only questioners_: the author of the question is hidden in each discussion. Answers and comments show names.
  - _Questioners and answerers_: every author in the forum is hidden.

Hidden authors are shown as **"Questioner"** or **"Answerer #1"**, **"Answerer #2"**, and so on. The number stays the
same within a discussion, so readers can see that two answers come from the same person without knowing who it is.
Users see their own posts as **"Anonymous (You)"**. Hidden authors get a neutral placeholder instead of their profile
picture; users still see their own picture on their own posts.

The names are hidden from **everyone**, including teachers and administrators. The only exception are authors who may
post with their name (next section).

### Posting with name in anonymous forums

Users with the capability _Always post with visible name, even in anonymous moodleoverflows_ are always shown with
their name, also in anonymous forums. This is useful if teachers want to answer with their name while the students
stay anonymous.

By default **no role** has this capability. An administrator allows it for the roles that should use it, for example
for _Non-editing teacher_ and _Teacher_ in _Site administration > Users > Permissions > Define roles_. Because the
capability reveals names, editing teachers cannot allow it in their course; managers and administrators can also allow
it for a single course or activity. Administrators do not have it automatically.

The capability is checked every time a post is shown, not when the post is written. This means:

- If a user **gets** the capability later, their name is also shown on all posts they wrote anonymously before. This
  happens, for example, when a former student becomes a tutor in the same course, when a course is reused or restored
  with its posts and a user has a different role there, when the capability is allowed in the course or the activity,
  or when the definition of a role is changed.
- If a user **loses** the capability, for example because their role is removed, their posts are anonymous again.
- Teachers who want to post anonymously on purpose, for example to start a discussion as if they were a student, must
  not have the capability in that forum.

Authors shown with their name still take a number in the discussion, so the hidden authors may start with
"Answerer #2". This keeps the numbers the same when someone gets or loses the capability.

### Anonymity cannot be undone

Participants write in an anonymous forum because they trust that their name stays hidden. As long as a forum has no
discussion, nobody has written anything yet, and every level can be chosen. Once there is a discussion, anonymity can
only be **increased**, never decreased: a forum with _Only questioners_ can be changed to _Questioners and answerers_,
but not back to _No_. The setting shows only the allowed choices.

### Site settings

- _Allow anonymous_, default on: teachers can make forums anonymous. If switched off, the setting disappears from the
  activity settings. Forums that are already anonymous **stay anonymous**.
- The description of this setting contains a link to a page that resets the anonymity of **all** forums on the site.
  This reveals the names in all existing posts and cannot be undone. Only use it if you are sure, for example on a test
  site. The page shows how many forums are affected before anything happens.

### Effects on other features

- Reputation from posts of hidden authors does not count (see [section 4](#reputation-and-anonymity)), and _Cross
  module reputation?_ is always off.
- The user statistics do not count posts and marks of hidden authors (see [section 6](#6-user-statistics)).
- Discussions can only be moved into forums that are at least as anonymous (see
  [section 12](#12-moving-discussions)).
- The global search does not show the author of anonymous posts. The search stores the author when a post is indexed,
  so a change of the capability _Always post with visible name_ only reaches the search when the post is indexed
  again, for example after it was edited.
- The search of the forum page does not search author names (see [section 1](#the-forum-page)).

---

## 8. Review (moderated forums)

In a moderated forum, new posts are checked by a teacher before the other participants can see them.

### Review settings

- **Site setting** _Allow moderated forums_, default on: teachers can make forums moderated.
- **Activity setting** _Review_, default _Nothing_:
  - _Nothing_: every post is visible immediately.
  - _Questions_: new questions must be approved; answers and comments are visible immediately.
  - _Questions and answers_: every new post must be approved.
- **Site setting** _Review possible after (secs)_, default `1800` (30 minutes): a teacher can only approve or reject a
  post after this time. This gives the author the chance to correct the post first.

### How a review works

1. A participant writes a post. It is marked as waiting for a review. Only the author and the reviewers can see it.
   Nobody can answer, vote or mark it yet.
2. Once the time _Review possible after_ is over, the reviewers receive a notification that a post needs a review,
   with the post itself. If the post was deleted, approved or rejected before, nothing is sent. The course page also
   shows the reviewers how many posts are waiting (a red badge such as _2 to review_ next to the forum).
3. A reviewer **approves** the post: now everybody sees it, and subscribers receive the usual notification. The
   author can no longer edit the post.
4. Or a reviewer **rejects** the post, optionally with a reason. The post is deleted and the author receives a
   notification with the reason and a copy of the post. Rejecting a question deletes the whole discussion.

Reviewers are users with the capability to review posts: by default non-editing teachers, editing teachers and managers
(see [section 16](#16-roles-and-capabilities)). The notification about a post waiting for review only goes to reviewers
who are enrolled in the course. Managers of a category or of the whole site can still review the post, but they are not
notified, so that looking into a course does not fill their inbox.

### Changing the settings

- If the activity setting is lowered or set to _Nothing_, new posts become visible immediately. Posts that are already
  waiting still have to be approved or rejected.
- If the site setting is switched off, all forums behave as if _Review_ were set to _Nothing_. Teachers no longer see
  the setting.

---

## 9. Limited answer mode

The limited answer mode controls **when** participants can answer. Questions can be asked at any time. Its settings are
in the section _Posting and moderation_ of the activity settings. Typical uses:

- Collect questions first, and open the forum for answers later (for example after a lecture).
- Set a deadline after which no more answers are accepted.

### Answer times

- **Activity setting** _Time at which students can start to answer_: before this time, students cannot write answers
  or comments.
- **Activity setting** _Time at which students can no longer answer_: after this time, students cannot write answers
  or comments.

Both are optional and can be combined. Rules:

- Both times must lie in the future when they are saved, and the end must be after the start.
- The start time can no longer be set once the forum contains answers. A warning in the settings explains this; only
  the end time can still be set.

While answering is closed, students see a note instead of the reply button. Teachers, for example to moderate, can
always answer: users with the capability _Answer while the limited answer mode does not allow answers_, by default
non-editing teachers, editing teachers and managers (see [section 16](#16-roles-and-capabilities)).

There is no site setting for this feature.

---

## 10. Subscriptions and notifications

Subscribed users receive a notification for each new post. Users can subscribe to a whole forum or only to single
discussions.

### Subscription modes

- **Activity setting** _Subscription mode_, default _Optional subscription_:

| Mode | Who is subscribed | Can participants change it? |
|---|---|---|
| _Optional subscription_ | nobody at first | yes, for the forum and for single discussions |
| _Auto subscription_ | all participants at first | yes, they can unsubscribe from the forum or from single discussions |
| _Forced subscription_ | all participants | no |
| _Subscription disabled_ | nobody, no mails are sent | no |

"Participants" means the users enrolled in the course who have the capability _Allow forced subscription_: by default
students and teachers. Other users, for example managers, can always decide for themselves (except in _Subscription
disabled_).

Participants subscribe with the button on the page of the forum, and to single discussions in the menu of the
discussion in the list of discussions; a small bell next to the title shows a subscription.

**What happens when the mode is changed:** all personal choices of the participants are **reset**, and the default of
the new mode applies to everyone. The settings page asks for confirmation before this happens.

### Following discussions

When users write a post, they automatically follow that discussion, if:

- they have not unsubscribed from this discussion before (their decision is kept),
- they do not already receive the mails of this discussion, for example because they are subscribed to the whole
  forum (then following would change nothing), and
- the setting _Forum auto-subscribe_ in their Moodle profile is switched on.

Unsubscribing from a discussion stops its mails, even if the user is subscribed to the whole forum.

### When notifications are sent

- A notification is sent once the **editing time** of the post is over (default one hour, see
  [section 2](#editing-time)), so it always contains the final version of the post. Changes made after that do not
  send a new notification.
- In moderated forums, the notification is sent when the post is approved, but not before its editing time is over.
  Reviewers who are subscribed also receive the notification about a post they approved themselves, like every other
  subscriber.
- Authors do not receive a notification about their own posts.
- **Site setting** _Maximal mailing time_, default `48` (hours): if a notification could not be sent within this many
  hours after it was due, it is dropped. This prevents a flood of old notifications when the Moodle cron has not run
  for a long time.
- In anonymous forums, notifications do not reveal the hidden authors.

A notification contains the post, a link to reply (if the user may reply) and links to unsubscribe from the
discussion or the forum (if the user may unsubscribe).

### Bell and email

Moodleoverflow sends its notifications through Moodle's messaging system. By default they appear in the notification
bell at the top of every page **and** as an email:

| Notification | Bell | Email |
|---|---|---|
| _Notification of new posts_ | on | on |
| _Daily digest of new posts_ | off | on |
| _Posts that need your review_ | on | on |
| _Rejection of your posts_ | on | on |

Each user can switch the bell and the email on or off for each kind in their _Preferences > Notification preferences_.
Administrators can change the defaults, or lock them, in _Site administration > General > Messaging > Notification
settings_.

The emails are sent from the no-reply address of the site in the language of the recipient. They are HTML emails with a
plain text version; users who set _Email format_ to _Plain text format_ in their profile get the plain text.

### Daily digest instead of single notifications

Users who chose a digest in their Moodle profile (_Preferences > Forum preferences > Email digest type_ is not _No
digest_) do not receive a notification for each post. Instead they receive **one digest per day** with the new posts of
all their courses, grouped by course and forum:

- _Subjects_: one line per discussion with the number of new posts and a link to the first of them.
- _Complete_: the same line, followed by every new post.

Before the digest is sent, every post is checked again: posts that were deleted in the meantime, or that the user may
no longer see, are left out. Users who switched the digest off in the meantime receive nothing for the posts that were
waiting. The digest is sent at 17:00 by default; the time can be changed in the scheduled task (see
[section 19](#19-reference-scheduled-tasks)).

### Other notifications

- Reviewers receive a notification when a post waits for their review (see [section 8](#how-a-review-works)).
- Authors receive a notification when their post is rejected, with the reason of the reviewer.

---

## 11. Read tracking

Read tracking highlights the posts a user has not read yet.

### Where users see unread posts

- On the **course page**, next to the activity: a badge such as _3 unread_ that leads to the forum.
- In the **list of discussions**: a badge such as _3 unread_ per discussion that jumps to the first unread post, and
  _Mark as read_ in the menu of the discussion.
- In the **activities overview** of the course (Moodle 5.1 and later): the button _Mark as read_ with the number of unread
  posts in the column _Unread posts_.

A post counts as read as soon as the user opens its discussion.

### Read tracking settings

- **Site setting** _Track unread posts_, default on: the main switch. If switched off, read tracking is off in all
  forums.
- **Activity setting** _Read tracking_:
  - _Optional_: tracking is on, but each participant can switch it off for this forum.
  - _Off_: no tracking.
  - _Forced_: tracking is always on and cannot be switched off.
- **Site setting** _Read tracking_ (default _Optional_): the choice that new forums get by default.
- **Site setting** _Allow forced read tracking_, default off: only if this is on, teachers can choose _Forced_. If it is
  switched off later, forums that were set to _Forced_ behave like _Optional_.

Participants switch tracking for a forum in the menu _Forum actions_ on the page of the forum, and in the activities
overview of the course (Moodle 5.1 and later).

### Old posts

To keep the site fast, Moodleoverflow does not track posts forever.

- **Site setting** _Read after days_, default `14`: posts that became visible more than this number of days ago count
  as read for everyone. In moderated forums the days count from the approval of a post, so an approved post is always
  shown as new to the participants for the full number of days.

The read information of such old posts is removed by a scheduled task once a night, at 02:00 by default. The time can
be changed on the page of scheduled tasks (see [section 19](#19-reference-scheduled-tasks)).

**What happens when "Read after days" is changed:** a smaller number makes older posts count as read immediately. A
larger number makes older posts appear unread again, also posts a user had already read if the nightly clean-up has
removed that information.

---

## 12. Moving discussions

Teachers can move a discussion to another Moodleoverflow in the same course, for example when a question was asked in
the wrong forum. _Move discussion_ is in the menu (_More_, three dots) of the discussion in the list of discussions.

- Only forums of the **same course** are offered.
- The target forum must be **at least as anonymous** as the current one, so that no hidden name is revealed by the
  move.
- Everything moves with the discussion: answers, comments, files and votes.
- A single discussion forum (see [section 1](#single-discussion)) takes a discussion only while it has none.
- The activity completion of the authors is updated in both forums (see [section 1](#activity-completion)).

By default, non-editing teachers, editing teachers and managers can move discussions.

---

## 13. Exporting posts

Teachers can download the posts of a forum as a file, for example to keep the discussions of a course or to evaluate
them in a spreadsheet. The entry _Export_ is in the menu _More_ of the forum. The page offers the file formats that are
enabled on the site (_Site administration > Plugins > Data formats_), by default CSV, Excel, OpenDocument, JSON, HTML
table and PDF.

The file has **one row per post, grouped by discussion**. The discussions come in the order of the forum page (newest
first); within a discussion the question comes first, then each answer followed by its comments, as on the page of the
discussion.

| Column | Content |
|---|---|
| _Discussion ID_, _Post ID_, _Parent post ID_ | numbers that connect the rows: a comment points to the post it replies to; the question has the parent `0` |
| _Discussion_ | the title of the discussion |
| _Type_ | _Question_, _Answer_ or _Comment_ |
| _Author_ | the name as the user who exports sees it (see below) |
| _Created_, _Modified_ | date and time (`YYYY-MM-DD HH:MM`) in the timezone of the user who exports |
| _Message_ | the text without formatting; embedded images appear as `[Image: alt text]`, embedded videos and audio as `[Media: title]` |
| _Words_ | the number of words, counted like the limits of [Length of posts](#length-of-posts) |
| _Upvotes_, _Downvotes_ | the votes the post received |
| _Marked as helpful_, _Marked as solution_ | how often the post was marked (`0` or `1`, more if several marks are allowed) |

The export shows nothing that the forum does not show:

- It only contains the posts the user who exports can see. Teachers who review posts also get the posts that still
  wait for their review; the file does not say which ones these are.
- In anonymous forums, hidden authors appear with their pseudonym (_Questioner_, _Answerer #1_, …), also for
  teachers, exactly as on the discussion page (see [section 7](#7-anonymous-mode)). Users with the capability _Always
  post with visible name_ appear with their name. Posts whose author was deleted (see
  [section 15](#15-privacy-backup-and-search)) appear as _Anonymous_.
- Attachments and the files embedded in posts are not included.

By default, non-editing teachers, editing teachers and managers can export (capability _Export the posts of a
moodleoverflow_, see [section 16](#16-roles-and-capabilities)).

---

## 14. Where users find Moodleoverflow outside the forum

- **Course page:** next to the activity, users see their number of unread posts, and reviewers see the number of posts
  waiting for review.
- **Activities overview of the course** (Moodle 5.1 and later): for each Moodleoverflow, users see and change their
  subscription and read tracking, and see their number of unread posts. On Moodle 4.5 and 5.0 there is no page that
  lists all Moodleoverflows of a course; its link (for example in the _Activities_ block) shows a short note instead.
- **User profile** (Moodle 5.3 and later): the entry _Overflow posts_ (section _Miscellaneous_) opens a page with the
  posts of that user across all courses, with filters. It only lists posts the viewer may see; posts written
  anonymously are not listed for other users. On older Moodle versions the entry is not shown.

---

## 15. Privacy, backup and search

- **Privacy (GDPR):** Moodleoverflow supports Moodle's privacy tools. When the data of a user is deleted, their posts
  stay in the discussions so that the answers of others still make sense, but the text and attachments are removed and
  the author is shown as **"Anonymous"**. Their votes stay without a name. Posts that wait for their daily digest are
  removed as well.
- **Backup and restore:** Moodleoverflows are included in course backups like any other activity, with or without user
  data.
- **Global search:** posts can be found with Moodle's global search, if it is enabled on the site. The author of an
  anonymous post is not shown (see [section 7](#effects-on-other-features)). The search box on the page of a forum
  works without the global search (see [section 1](#the-forum-page)).

---

## 16. Roles and capabilities

The capabilities can be changed in _Site administration > Users > Permissions > Define roles_, or per course and
activity. The table shows the defaults. Capabilities that reveal personal data (_View total ratings_, _Always post with
visible name_, _Export the posts of a moodleoverflow_) can only be changed per course or activity by managers and
administrators, not by editing teachers.

| Capability | What it allows | Default roles |
|---|---|---|
| _View discussions_ | see the forum | guest, authenticated user on the front page, student, teacher, editing teacher, manager |
| _Start new discussions_ | ask questions | student, teacher, editing teacher, manager |
| _Reply to posts_ | write answers and comments | student, teacher, editing teacher, manager |
| _Rate posts_ | vote, and mark answers to one's own questions as helpful | student, teacher, editing teacher, manager |
| _Create attachments_ | attach files | student, teacher, editing teacher, manager |
| _Delete own posts_ | delete own posts within the editing time | student, teacher, editing teacher, manager |
| _Edit any post_ | edit posts of others at any time | teacher, editing teacher, manager |
| _Delete any post_ | delete posts of others at any time | teacher, editing teacher, manager |
| _Mark a post as solution_ | mark solutions | teacher, editing teacher, manager (prohibited for students) |
| _Review posts_ | approve and reject posts | teacher, editing teacher, manager |
| _Move topic_ | move discussions to another forum | teacher, editing teacher, manager |
| _Export the posts of a moodleoverflow_ | download the posts they can see as a file (see [section 13](#13-exporting-posts)) | teacher, editing teacher, manager |
| _Answer while the limited answer mode does not allow answers_ | answer and comment while the limited answer mode is closed | teacher, editing teacher, manager |
| _Write posts beyond the post limits_ | ask and answer without the limits of _Posts per participant_ (see [section 2](#number-of-posts)) | teacher, editing teacher, manager |
| _View total ratings_ | see the user statistics (if enabled on the site) | teacher, editing teacher, manager |
| _Always post with visible name, even in anonymous moodleoverflows_ | be shown with their name in anonymous forums, also on older posts (see [section 7](#posting-with-name-in-anonymous-forums)) | none |
| _Allow forced subscription_ | be subscribed by the subscription mode | student, teacher, editing teacher, authenticated user on the front page |
| _Add a new Moodleoverflow_ | create the activity | editing teacher, manager |

---

## 17. Reference: all site settings

_Site administration > Plugins > Activity modules > Moodleoverflow_

| Setting | Default | What it does | More |
|---|---|---|---|
| Discussions per page | 10 | discussions shown per page | [2](#discussions-per-page) |
| Maximum attachment size | 500 KB | default for new forums | [2](#attachments) |
| Maximum number of attachments | 9 | default for new forums | [2](#attachments) |
| Maximum amount of time during which a post can be edited by its owner (sec) | 3600 | editing and deleting time; notifications wait for it | [2](#editing-time) |
| Read tracking | Optional | default for new forums | [11](#read-tracking-settings) |
| Track unread posts | on | main switch for read tracking | [11](#read-tracking-settings) |
| Allow forced read tracking | off | teachers may force read tracking | [11](#read-tracking-settings) |
| Read after days | 14 | older posts count as read | [11](#old-posts) |
| Allow anonymous | on | teachers may make forums anonymous | [7](#site-settings) |
| Allow teachers to disable rating and reputation | on | teachers may switch ratings and reputation off | [3](#switching-ratings-off) |
| Allow rating changes | on | users may change their vote | [3](#votes) |
| Allow moderated forums | on | teachers may require a review | [8](#review-settings) |
| Review possible after (secs) | 1800 | waiting time before a review; reviewers are notified after it | [8](#review-settings) |
| Reputation: Vote. | 1 | points for voting | [4](#how-many-points) |
| Reputation: Downvote | -5 | points for a received downvote | [4](#how-many-points) |
| Reputation: Upvote | 5 | points for a received upvote | [4](#how-many-points) |
| Reputation: Solution | 30 | points for a received solution mark | [4](#how-many-points) |
| Reputation: Helpful | 15 | points for a received helpful mark | [4](#how-many-points) |
| Maximal mailing time | 48 | notifications delayed by more than this (hours) are dropped | [10](#when-notifications-are-sent) |
| Show cumulative user statistics | on (new sites) | teachers may see user statistics | [6](#6-user-statistics) |

---

## 18. Reference: all activity settings

Besides the standard settings of every activity (name, description, availability, completion and so on):

| Section | Setting | Default | More |
|---|---|---|---|
| General | Typical use | none (only while the forum has no discussion) | [1](#typical-uses-presets) |
| Posting and moderation | Single discussion | off | [1](#single-discussion) |
| Posting and moderation | Anonymous | No | [7](#7-anonymous-mode) |
| Posting and moderation | Review | Nothing | [8](#8-review-moderated-forums) |
| Posting and moderation | Words per post (minimum, maximum) | 0 (no limit) | [2](#length-of-posts) |
| Posting and moderation | Posts per participant (questions, answers and comments, period) | 0 (no limit), per day | [2](#number-of-posts) |
| Posting and moderation | Time at which students can start to answer | not set | [9](#9-limited-answer-mode) |
| Posting and moderation | Time at which students can no longer answer | not set | [9](#9-limited-answer-mode) |
| Rating and reputation | Allow post ratings? | Yes | [3](#switching-ratings-off) |
| Rating and reputation | Allow user reputation? | Yes | [4](#activity-settings) |
| Rating and reputation | Cross module reputation? | Yes | [4](#activity-settings) |
| Rating and reputation | Allow negative reputation? | Yes | [4](#activity-settings) |
| Rating and reputation | Display first | Helpful | [3](#the-order-of-answers) |
| Rating and reputation | Multiple marks? | off | [3](#marks-helpful-and-solution) |
| Subscription and tracking | Subscription mode | Optional subscription | [10](#subscription-modes) |
| Subscription and tracking | Read tracking | site default | [11](#read-tracking-settings) |
| Grade | Maximum grade, Scale factor, Grade to pass, Grade category | not graded | [5](#5-grading) |
| Attachments | Maximum number of attachments | site default | [2](#attachments) |
| Attachments | Maximum attachment size | site default | [2](#attachments) |
| Completion conditions | Write posts (questions, answers or comments) | off | [1](#activity-completion) |

Some settings only appear if the site allows them: _Anonymous_ (site setting _Allow anonymous_), _Review_ (_Allow
moderated forums_), _Allow post ratings?_ and _Allow user reputation?_ (_Allow teachers to disable rating and
reputation_), and the choice _Forced_ for read tracking (_Allow forced read tracking_).

---

## 19. Reference: scheduled tasks

Moodleoverflow uses Moodle's cron. The scheduled tasks can be found in _Site administration > Server > Tasks >
Scheduled tasks_, where their times can also be changed.

| Task | Default schedule | What it does |
|---|---|---|
| Moodleoverflow job to send the daily digest of new posts | daily at 17:00 | sends the daily digest to users with a digest (see [section 10](#daily-digest-instead-of-single-notifications)) |
| Moodleoverflow maintenance job to clean old read records | daily at 02:00 | removes read information about old posts (see [section 11](#old-posts)) |

The notification about a new post and the notification to the reviewers are **ad hoc tasks**: each is created with the
post and runs once at the right time, after the editing time or after _Review possible after_. They do not appear in
the list of scheduled tasks; waiting ones can be found in _Site administration > Server > Tasks > Ad hoc tasks_.

If the cron does not run, no notifications or digests are sent and old read information is not cleaned up.
