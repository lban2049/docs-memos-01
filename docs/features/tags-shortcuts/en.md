# Tags and Shortcuts

**Parent Topic**: [Feature Usage Guide](/features)

Tags and shortcuts are essential tools in Memos for organizing and quickly accessing notes. Tags are used to categorize notes, while shortcuts are used to save frequently used filter conditions.

## Tags

### What are Tags

Tags are keywords embedded in note content, marked with the `#` symbol. Memos automatically recognizes and extracts tags to help you organize and retrieve notes.

### Using Tags

Add tags directly in note content using the `#` symbol:

```markdown
Learned about #golang concurrency programming today.

Main topics:
- goroutine
- channel
- sync package

#programming #study-notes #2024
```

**Tag Rules:**
- Start with `#`
- Can contain Chinese characters, English letters, and numbers
- Cannot contain spaces (use hyphens instead)
- Case-sensitive (`#Golang` and `#golang` are different tags)

### Viewing Tags

The system automatically aggregates all tags and displays the tag list in the sidebar. You can:
- View all tag lists
- See the number of notes for each tag
- Filter notes by tag

### Tag Filtering

Click on a tag to filter and display all notes containing that tag:

```
filter: tag == "golang"
```

Multi-tag filtering is supported:

```
filter: tag == "golang" && tag == "study-notes"
```

### Tag Management

**Renaming Tags:**

Tags don't have a standalone rename function. To rename:
1. Search for all notes containing the old tag
2. Batch edit and replace with the new tag

**Deleting Tags:**

Simply remove the tag from note content, and the system will automatically update the tag list.

### Tag Best Practices

1. **Use Meaningful Tags**: `#project-name` is better than `#A`
2. **Hierarchical Tags**: Use hyphens to create hierarchy, such as `#work-project1`, `#work-project2`
3. **Control Quantity**: Avoid adding too many tags to one note (recommend 3-5)
4. **Consistent Naming**: Maintain consistency in tag naming
5. **Regular Organization**: Merge similar tags and delete unused tags

## Shortcuts

### What are Shortcuts

Shortcuts are saved filter conditions used to quickly access specific note collections.

### Creating Shortcuts

1. Set the filter conditions you want
2. Click "Save as Shortcut"
3. Enter a shortcut name
4. Save

**Example Shortcuts:**

**Work Notes:**
```
filter: tag == "work"
```

**This Week's Notes:**
```
filter: display_time > "2024-01-01"
```

**Important Notes:**
```
filter: tag == "important" && pinned == true
```

### Viewing Shortcuts

Shortcuts are displayed in the sidebar. Click to quickly apply filter conditions.

### Managing Shortcuts

**Editing Shortcuts:**

Update shortcuts via API:

```bash
PATCH /api/v1/shortcuts/{id}

{
  "title": "New Title",
  "filter": "tag == \"new-tag\""
}
```

**Deleting Shortcuts:**

```bash
DELETE /api/v1/shortcuts/{id}
```

**Sorting Shortcuts:**

Shortcuts are sorted by the `row_status` field. You can adjust the order by updating this field.

### Shortcut Best Practices

1. **Common Scenarios**: Create shortcuts for frequently used filter conditions
2. **Clear Naming**: Use descriptive names like "This Week's Work", "To-Do Items"
3. **Moderate Creation**: Avoid creating too many shortcuts (recommend 5-10)
4. **Regular Cleanup**: Delete shortcuts that are no longer used

## Combined Usage

Tags and shortcuts can be used together to achieve more powerful note organization:

### Scenario Examples

**Project Management:**
- Tags: `#projectA`, `#projectB`, `#todo`, `#completed`
- Shortcuts:
  - "Project A To-Do": `tag == "projectA" && tag == "todo"`
  - "Completed Projects": `tag == "completed"`

**Study Notes:**
- Tags: `#golang`, `#python`, `#algorithms`, `#data-structures`
- Shortcuts:
  - "This Week's Study": `tag == "study-notes" && display_time > "2024-01-01"`
  - "To Review": `tag == "to-review"`

**Daily Records:**
- Tags: `#diary`, `#inspiration`, `#reading-notes`
- Shortcuts:
  - "This Month's Diary": `tag == "diary" && display_time > "2024-01-01"`
  - "Inspiration Collection": `tag == "inspiration"`

<!-- afs:image id="tags-shortcuts-workflow" key="memos-organization-workflow" desc="Workflow diagram of tags and shortcuts, showing how to use tags for categorization and shortcuts for quick access to notes" -->

## Filter Syntax

### Basic Syntax

Memos uses CEL (Common Expression Language) for filtering:

**Comparison Operators:**
- `==`: Equal to
- `!=`: Not equal to
- `>`: Greater than
- `<`: Less than
- `>=`: Greater than or equal to
- `<=`: Less than or equal to

**Logical Operators:**
- `&&`: AND
- `||`: OR
- `!`: NOT

**String Operations:**
- `contains`: Contains
- `startsWith`: Starts with
- `endsWith`: Ends with

### Filter Examples

**Filter by Tag:**
```
tag == "golang"
tag != "private"
```

**Search by Content:**
```
content contains "docker"
content contains "golang" && content contains "concurrency"
```

**Filter by Visibility:**
```
visibility == "PUBLIC"
visibility != "PRIVATE"
```

**Filter by Creator:**
```
creator == "users/1"
```

**Filter by Time:**
```
display_time > "2024-01-01T00:00:00Z"
create_time < "2024-12-31T23:59:59Z"
```

**Combined Filtering:**
```
tag == "golang" && visibility == "PUBLIC" && content contains "tutorial"
```

## Usage Tips

### Tag Tips

1. **Color Tags**: Use fixed tags to indicate status, such as `#red-urgent`, `#green-completed`
2. **Time Tags**: Use year-month tags for archiving, such as `#2024`, `#2024-01`
3. **Type Tags**: Use tags to indicate note type, such as `#article`, `#idea`, `#excerpt`

### Shortcut Tips

1. **Inbox Mode**: Create an "Inbox" shortcut to display uncategorized notes
2. **Dashboard**: Create a "Today's Summary" shortcut to view all notes from today
3. **Archive**: Create an "Archive" shortcut to display old notes

### Search Tips

1. **Exact Search**: Use quotes for exact matching, such as `content contains "\"Hello World\""`
2. **Exclusion Search**: Use `!` to exclude specific conditions, such as `!(tag == "private")`
3. **Regular Expressions**: Although CEL doesn't directly support regex, you can combine multiple conditions

---

**Related Topics**:
- [Memo Management](/features/memo-management) - Using tags in notes
- [API Reference](/api/other) - Shortcuts API documentation