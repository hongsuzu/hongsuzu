# Hi, I'm Wen Hao 👋

I'm currently interning at **AMD**. My work there is under NDA, so this profile shows my personal projects.

I like taking raw, messy data and finding out what's really going on in it: following how data moves,
parsing it frame by frame, and showing it so a person can understand it at a glance. Game replays are
my favourite playground. They're dense, binary, change between patches, and hold the whole story of
a match if you can decode them.

I enjoy picking up new libraries and formats. A lot of my time goes into reading parser source code,
undocumented file formats and API quirks until the data makes sense.

## 🔭 Projects

### [dota2-local-tracker](https://github.com/hongsuzu/dota2-local-tracker)
A local-first Python tool that turns Dota 2 matches into post-game coaching.
- Reads live game state through Dota 2's Game State Integration and stores it in SQLite
- Parses full replays to rebuild every second of a match for all ten players: positions, HP/mana,
  net worth, items, wards, smokes, vision and fights
- Automated harvester that collects high-rank replays from the OpenDota API, checks each one against
  OpenDota's stats, and keeps only compact match data
- Working toward a fight win-probability model and movement review that flags questionable decisions

### CS:GO replay parser & viewer *(with a friend)*
Parses CS:GO demo files tick by tick and replays the whole match in a GUI, so you can watch every
player's movement and the round's events play out.

## 🛠️ Tools I use
Python · pandas · NumPy · SQLite · replay/demo parsing · data visualization · REST APIs

## 📫 Reach me
Open an issue on any of my repos, or connect with me on [LinkedIn](#).

Before posting:

- CS:GO project: add its link once you know its repo URL (yours or your friend's) and fix the details if I got anything wrong. I only had your one-line description, so I kept it general. Credit your friend by their GitHub handle if they'd like that.
- LinkedIn: replace the (#) link with your profile URL, or delete that line.
- The Dota model: the README says "working toward" because it isn't trained yet. Change it to describe results once it is.
- AMD: check that your internship agreement allows naming AMD on GitHub. Most do, but some teams ask you not to. If yours does, use "Software intern" with no company instead.
