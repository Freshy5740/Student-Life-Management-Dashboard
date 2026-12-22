---
type: course
area: school
course: "{{VALUE:class}}"
term:
---
# {{VALUE:class}}

**When and where:** 
**Help:** office hours, tutoring

## Dates
Add exams here once the syllabus is out.

## Notes
Press **+ New** in this table to add a note. It stays inside this class.

```base
filters:
  and:
    - file.inFolder(this.file.folder)
    - type != "course"
views:
  - type: table
    name: Notes
    order:
      - file.name
      - type
      - date
    sort:
      - property: date
        direction: DESC
```
