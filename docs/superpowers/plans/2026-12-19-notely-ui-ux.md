# Notely UI/UX Modernization Implementation Plan

> **For agentic workers:** Execute the tasks incrementally and validate each UI batch through XML/resource checks and the GitHub Actions build.

**Goal:** Modernize Notely’s Android Java/XML interface with a distinctive Yonte-inspired Material 3 visual language while preserving data, navigation, signing, and existing behavior.

**Architecture:** Keep the existing Java/XML architecture and current `ui/data/model/util` package boundaries. Centralize visual decisions in theme attributes, dimensions, colors, and reusable drawables; update screens only where composition needs to change. No new UI framework or dependency is added.

**Tech Stack:** Android Java/XML, existing Android framework widgets, RecyclerView, semantic theme attributes, light/dark resource qualifiers, GitHub Actions as authoritative build.

**Spec:** `DESIGN_RULES.md` and Yonte UI/UX principles.

## Global Constraints

- Preserve `applicationId "com.example.notesapp"` and the existing release signing secrets/configuration.
- Do not add libraries automatically.
- Preserve Arabic/LTR and English/RTL behavior through Android resource/layout direction support.
- Use semantic theme attributes instead of per-screen hex colors.
- Keep interactive targets at least 48dp and preserve existing note persistence and navigation behavior.
- Validate XML/resource changes, run unit tests/build through GitHub Actions, and inspect the final diff before claiming completion.

---

### Task 1: Establish shared visual tokens

**Files:**
- Modify: `app/src/main/res/values/dimens.xml`
- Modify: `app/src/main/res/values/themes.xml`
- Modify: `app/src/main/res/values-night/themes.xml`
- Modify: `app/src/main/res/values/attrs.xml` only if a semantic role is missing
- Modify: existing shared button/card/ripple drawables only when needed

- [ ] Define shared spacing, corner, touch-target, and typography dimensions using the project’s 4/8dp rhythm.
- [ ] Ensure light and dark themes expose readable semantic surface, text, outline, icon, primary, danger, and ripple roles.
- [ ] Keep existing colors as the baseline and verify contrast before changing them.

### Task 2: Improve the main notes surface

**Files:**
- Modify: `app/src/main/res/layout/activity_main.xml`
- Modify: `app/src/main/res/layout/item_note.xml`
- Modify: `app/src/main/java/com/example/notely/ui/NotesAdapter.java` only for presentation/accessibility state
- Modify: `app/src/main/res/drawable/item_note_background*.xml` only for visual states

- [ ] Improve app-bar hierarchy and search affordance without changing navigation behavior.
- [ ] Give note cards clearer title/preview/date hierarchy, consistent spacing, ripple feedback, and accessible pin semantics.
- [ ] Preserve pinned, colored, empty, and search-empty states.
- [ ] Keep the FAB primary and reachable with a 48dp+ target.

### Task 3: Improve editor focus and save feedback

**Files:**
- Modify: `app/src/main/res/layout/activity_note_editor.xml`
- Modify: `app/src/main/java/com/example/notely/ui/NoteEditorActivity.java`
- Modify: `app/src/main/res/values/strings.xml`
- Modify: `app/src/main/res/values-ar/strings.xml`

- [ ] Make title/content hierarchy calmer and improve keyboard/editor spacing.
- [ ] Add a quiet saved/saving state rather than success toasts for every autosave.
- [ ] Preserve autosave debounce, final save on exit, pin/color behavior, and validation limits.
- [ ] Ensure Arabic and English labels remain localized.

### Task 4: Align settings and trash screens

**Files:**
- Modify: `app/src/main/res/layout/activity_settings.xml`
- Modify: `app/src/main/res/layout/activity_trash.xml`
- Modify: `app/src/main/res/layout/view_header.xml`
- Modify: related strings/drawables only where necessary

- [ ] Apply the same section hierarchy, row heights, button styles, and empty-state treatment.
- [ ] Preserve backup, update-check, language, theme, trash, and navigation behavior.

### Task 5: Verification and delivery

**Files:**
- Test: existing unit tests and GitHub Actions workflow

- [ ] Run `git diff --check` and resource/reference checks.
- [ ] Run `./gradlew testDebugUnitTest` when SDK is available; otherwise use GitHub Actions.
- [ ] Verify light/dark and Arabic/English resource coverage by inspection.
- [ ] Build debug and release APKs through GitHub Actions.
- [ ] Commit and push only the UI/UX batch after fresh verification; preserve signing configuration.
