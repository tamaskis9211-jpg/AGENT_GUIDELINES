# UI/UX guide (every project)

How to use it:
- Read it before building or changing any screen, page or flow.
- Skip the sections whose "When" doesn't apply.
- The project's own design docs (tokens, components, brand) come first for
  look and feel; this file covers how screens must behave and be organised.
- The reviewer subagent uses the checklist at the end on every batch that
  changes a screen.

---

## 0. Identity first — when starting a new product

- **Before building any screens, write a short design direction:**
  - who it's for, and the mood;
  - a small palette (4–6 tokens);
  - a type pairing;
  - one signature element (a shape, a motif, a way of moving) that makes it
    recognisable.
- **Critique it:** "would this look like every other app?" If yes, change it.
  Avoid the generic defaults: the system font only, neutral grey and blue,
  identical rounded cards, stock icons used everywhere.
- **The rules below shape behaviour, never the look.** Two products that
  follow this whole guide should still look nothing alike.

## 1. Core principles — always

- **Simplicity:** one main goal per screen. Remove anything that doesn't
  serve it.
- **Visual hierarchy:**
  - The most important thing is the most prominent, and there is one primary
    action per screen.
  - Order the rest by size, weight, colour and position, in order of
    importance.
  - The single item that looks different gets noticed (Von Restorff), so
    spend that only on the primary action.
- **Feedback and responsiveness:**
  - Every action gets a visible response within ~100 ms.
  - Anything slower than ~400 ms shows progress (the Doherty threshold;
    people stay in flow below it).
  - Users always know what the system is doing.
- **Accessibility:** see §9. It is not optional.
- **Consistency (Jakob's law):** users expect your product to work like the
  ones they already use. Follow platform conventions; the same action looks
  and works the same everywhere in the product.
- **User control:** undo and cancel wherever possible; the user is never
  trapped (there is always a way back or out).
- **Recognition over recall:** show options and context; don't make people
  remember things from another screen.
- **Tesler's law:** some complexity can't be removed. The product absorbs it
  (smart defaults, autofill, parsing), not the user.
- **Postel's law:** accept messy input (spaces, case, pasted codes, other
  formats) and normalise it; output clean, consistent results.
- **Aesthetic-usability effect:** a polished look makes the product feel
  easier and earns patience. Polish matters, but never at the cost of
  usability.

## 2. Perception and grouping — always

- **Proximity:** items close together read as a group. Spacing is the
  cheapest way to group things.
- **Similarity:** items that look alike seem to do the same thing. Same style
  for the same function, different style for different functions.
- **Common region:** a shared background or border groups items.
- **Uniform connectedness:** related items are visually connected (a shared
  box, a line, a colour); unrelated ones are not.
- **Closure and Prägnanz:** people complete simple shapes and see the
  simplest form. Use simple, recognisable shapes and icons; don't over-draw
  borders where grouping already shows.
- **Figure-ground:** the foreground is clearly separated from the background.
  Modals dim what's behind them, and text never sits on a busy image without
  an overlay.
- **Chunking (Miller's law):** break information into small groups of up to
  about 5–7 items: codes as `ABC-123-XYZ`, long forms as steps, long pages
  as sections.

## 3. Decisions and behaviour — always

- **Choice overload and Hick's law:** decision time grows with the number of
  options. Offer few choices per decision, with a recommended default, and
  hide advanced options until asked for (progressive disclosure).
- **Fitts's law:** frequent and important targets are large and near the
  thumb or cursor; destructive ones are smaller and farther away.
- **Serial position:** the first and last items are remembered best, so put
  key items there (navigation, lists, onboarding).
- **Peak-end rule:** people judge an experience by its best moment and its
  end. Make finishing feel good: a clear result, a celebration, a next step.
- **Goal gradient and the Zeigarnik effect:** visible progress and unfinished
  tasks motivate ("2 of 4 groups found", a progress bar, "continue where you
  left off").
- **Parkinson's law:** tasks expand to the time allowed. Set short, clear
  expectations ("about 1 minute"); autofill and defaults keep tasks short.
- **Banner blindness:** people skip anything that looks like an ad or a
  banner. Put important messages inside the user's task, in the same style as
  the content, never in banner-like boxes at the edges.

## 4. Layout and visual system — always, for anything with a screen

- **Spacing:** a scale (4 or 8 pt steps), a grid, consistent margins.
- **Responsive and mobile-first:** design for the smallest screen first. Mind
  safe areas (notches, the home bar, rounded corners). No horizontal
  scrolling on pages.
- **Typography:**
  - at most two typefaces, and a type scale;
  - body text at least 16 px (or the platform default);
  - lines of 45–75 characters, line height about 1.4–1.6;
  - text that scales with the user's settings.
- **Colour:**
  - a small token palette;
  - contrast of at least 4.5:1 for text, and 3:1 for large text, icons and
    control borders;
  - meaning never by colour alone (add an icon, text or pattern);
  - designed for both light and dark mode, following the system setting by
    default (never locked to light);
  - red against green is unreadable for many colour-blind people: never the
    only difference between two states.
- **Design system:** shared tokens and components. No one-off styles; a new
  pattern becomes a component.
- **Orientation:** decide it with the user, never by default. A phone app
  locked to portrait is letterboxed when resized, and Android 16 ignores the
  lock on screens 600 dp and wider (apps targeting API 36): design that
  layout too.
- **Edge to edge (Android):** enforced since Android 15.
  - Backgrounds, app bars and dividers draw under the status and navigation
    bars; the gesture bar stays transparent (no background or scrim).
  - Text and controls stay inside the system-bar and display-cutout insets.
  - No tap or drag target in the system gesture areas (the left and right
    edges, the bottom): the system takes those gestures first.
  - Status-bar icons are set light or dark to stay readable on what is
    behind them.
- **Large screens:** content, forms and buttons get a maximum width, never
  stretched full width; a bottom sheet may become a side sheet; one pane on
  compact widths, up to two on medium.
- **Images:**
  - no text baked into pictures (it can't be translated, resized or read by
    a screen reader);
  - vector formats first; raster images in every density the platform needs;
  - say how each picture crops and scales at each size, so its subject is
    never cut off.

## 5. Interaction — always, for anything with a screen

- **Touch and click targets:** at least 44×44 pt (iOS) or 48×48 dp (Android
  and web), with space between them.
- **Buttons say what they do** ("Save word", "Send code"), not "OK" or
  "Submit".
- **States for every control:** default, pressed, focused, disabled,
  loading, and hover on the web.
- **Codes and links people pass on** get a copy or share button.
- **Destructive actions:**
  - offer undo where possible;
  - otherwise ask for confirmation, naming what will be lost;
  - the destructive button looks distinct, and is never the default or the
    most prominent option.
- **Gestures:** always have a visible alternative; never the only way to do
  something.
- **Back (Android):** system back retraces the user's steps and may leave the
  app; the ← "up" arrow in the top bar moves one level up in the app's own
  hierarchy. Never confuse the two.
  - Support predictive back (the system previews where back leads): don't
    swallow the back gesture, and add no custom gestures at the screen edges.
- **Full screen (immersive mode):** only when it helps more than the extra
  space does (video, reading, a game that must not be left by accident).
  The system bars are never hidden for good: a swipe or tap brings them back.
- **Motion:**
  - purposeful: it shows where things come from and go, and gives feedback;
  - respects Reduce Motion;
  - never blocks input;
  - reviewed with `~/.claude/skills/review-animations/` (its `SKILL.md` and
    `STANDARDS.md`): a brief's motion spec before the brief is approved,
    and the code whenever it adds or changes motion. The project's own
    motion rules win where they differ.

## 6. Forms and input — when there are inputs

- A visible label for every field (a placeholder is not a label).
- Password fields have a show/hide button and are masked by default.
- The field being typed in is never hidden by the on-screen keyboard: the
  layout moves it up or pins it to the keyboard.
- Show password (and username) requirements before the user types, not only
  in the error.
- Never pre-fill a password in a reset or recovery flow.
- Ask only for what's needed; mark optional fields, not required ones.
- The right keyboard type, autofill and autocomplete hints, sensible
  autocapitalisation.
- **Validation:** check inline on leaving a field and again on submit; show
  errors next to the field, in plain words, saying how to fix it.
- **Never lose input:** keep what was typed after an error, a reload or a
  network failure.
- Accept flexible formats (Postel's law); format as the user types where it
  helps (codes, phone numbers).
- Normalise text to Unicode NFC before comparing, storing or matching it,
  and compare with the language's own case rules (not English ones).

## 7. Navigation and structure — always

- The user always knows where they are, how they got there and how to go
  back. Back works as the platform expects (the Android back button,
  browser history).
- 3–5 top-level destinations at most; group the rest.
- Deep links and shared links open the right place, even when the user isn't
  signed in or the app is cold-started.
- Search where content is large; filters show what is active and how to
  clear them.
- Web pages outside the product open in the system browser (or its custom
  tab), not in the app's own WebView.

## 8. States and messages — always, for anything with a screen

- **Design every state:** loading (skeletons beat spinners for content),
  empty, error, offline, partial, success. See also `LAUNCH.md` §5.
- **Empty states** explain what will be here, and offer the first action.
- **Error messages:**
  - say what happened and what to do next, in plain words;
  - never a raw code or a stack trace;
  - never blame the user.
- **Prevent errors before reporting them:** constraints, defaults,
  confirmations, disabled states that say why.
- **Notices:** short-lived ones for confirmations (toasts), blocking dialogs
  only for decisions. Never stack several at once.

## 9. Accessibility — always (WCAG 2.2 AA)

- **Contrast and colour:** see §4.
- **Labels:** every control has an accessible name and role (screen
  readers). Decorative images are hidden; meaningful ones have alt text.
- **Text and zoom:** works at the largest system text size and 200% zoom
  without cut-off or overlapping text.
- **Keyboard (web):** everything is reachable and usable by keyboard, with a
  visible focus ring, a logical focus order, and no focus traps. Dialogs
  move focus in and return it. Pages start with a "skip to content" link.
- **Changes are announced:** dynamic changes (toasts, errors, results) reach
  screen readers through live regions or announcements.
- **Motion:** respect Reduce Motion; nothing flashes more than 3 times a
  second.
- **Time limits:** none without a way to extend them, unless the timing is
  the point of the game.
- **Gestures and grouping:** every gesture-only action also has an
  accessibility action; related elements are grouped so a screen reader
  moves through them in sensible blocks.
- **Testing:** test with the platform screen reader (VoiceOver, TalkBack) on
  the main flows before a release. On Android also run Accessibility Scanner
  and try the main flow with Switch Access and Voice Access.

## 10. Content and microcopy — always

- Plain, short, active sentences in the user's language; the same word for
  the same thing everywhere.
- Front-load the key words (headings, buttons, notifications).
- Numbers, dates and currencies in the user's locale format.
- Leave room for longer translations (Hungarian and German run 30%+ longer
  than English); support right-to-left layouts if those languages are
  planned.

## 11. Onboarding, settings and help — when there are new users or settings

- Let people do the main thing quickly; teach in context at the moment
  it's needed, not with long upfront tours.
- Tours and tips can be skipped and are never shown again once dismissed;
  help stays reachable later (a rules or help screen).
- A longer setup can be left and resumed where it stopped; its progress
  shows as a stepper or progress bar, never as something that could pass for
  decoration.
- Ask for permissions (notifications, location, camera) in context, right
  before the feature needs them, and explain why. Work without them.
- **Settings:**
  - respect the device's own settings (text size, theme, sound): don't copy
    or override them, they can be accessibility needs. Add only what the
    product needs beyond them;
  - polite defaults: what most people would pick, low battery and data use,
    interrupting only when it matters;
  - frequent preferences sit next to the feature they change; Settings
    holds the rare ones;
  - more than about 15 settings: group them into subscreens, each titled
    exactly as the setting that opens it;
  - labels are short and neutral ("Block…", not "Don't…"), without vague
    verbs (Set, Change, Manage, Use); supporting text shows the current
    state;
  - the menu item is called "Settings" (not "Options" or "Preferences") and
    stays reachable when signed out.
- **Help:** "Help" and "Send feedback" live in secondary places (a menu, the
  end of a drawer, Settings), common questions first; Privacy and Terms sit
  lower down.

## 12. Performance as UX — always

- Perceived speed matters as much as real speed: instant feedback,
  optimistic updates (with rollback on failure), skeletons, preloading the
  likely next step.
- Small bundles and images, fast start-up, no layout shift while loading
  (budgets: `LAUNCH.md` §3; web specifics: §6).

## 13. Notifications — when the product sends them

- Only for things the user cares about, in the user's language, never
  marketing disguised as information.
- **Never send:** "come back" nudges with nothing in them ("Haven't seen you
  in a while!"), requests to rate the app, holiday or birthday greetings,
  adverts or cross-promotion (Google Play forbids these), anything before the
  first launch, errors the app recovers from by itself, background syncs.
- **Asking:** first explain the benefit in the product's own, dismissable UI
  at the moment it matters; if the user dismisses it, don't show the system
  permission dialog.
- **Writing:** title at most 30 characters with the key information, text at
  most 40 and not repeating the title; never the app name (the header shows
  it).
- Tapping one opens the right place.
- They are easy to turn off, by type (Android: one channel per type, with an
  honest importance; nothing unimportant made to look urgent).
- Out-of-date ones are removed; several of the same kind are grouped, and
  each still makes sense on its own.
- Lock-screen visibility is set (public, private or secret); see also
  `SECURITY.md` §11.

## 14. Trust and ethics — always

- **No dark patterns:**
  - hidden costs;
  - pre-ticked consent;
  - forced continuity;
  - confirm-shaming;
  - fake urgency or scarcity;
  - disguised ads;
  - cancellation that is hard to find.
- Clear pricing: what is free, what costs money, before the user commits.
- Say what happens to the user's data, in plain words, where it matters.

## 15. Validation — before a release

- Look at the real screens, every time a screen changes (not only before a
  release): screenshots in the worst case, the smallest supported width
  (320 pt/dp) with the largest text size, in light and dark mode, plus one
  normal-size view. Tests alone don't show what users see.
- Make it a tool, not a memory: a project script that renders every screen
  in those conditions, run on every screen change (the project's
  environment notes say which). The tool enforces its own coverage:
  - it fails when a screen (route) has no screenshot, with an explicit skip
    list for routes that only redirect;
  - each shot checks that it shows the screen it is named after (a marker
    text), so a redirect can't pass as that screen;
  - the worst case forces the state under test (a seeded draw, a fixture),
    rather than hoping a random run reaches it;
  - default and placeholder names are worst-case names too (they are often
    the longest).
- Look at every drawn image (app or game icon, mockup, illustration) at
  full size and at the size it is shown (an icon at 48 px). Letters in a
  row share one baseline and cap height (accents above it), and no mark
  touches a glyph. Check by measuring the drawn pixels, not by eye alone.
- In mockups, a temporary state (a vote, a pop-up, a notice) must not look
  like a permanent control: label it in the caption ("what the others see
  when…") or show it on its own screen.
- A web or desktop render is not the phone: native dialogs, some colours
  and native controls look and behave differently. The report lists what
  the screenshots can't show.
- A heuristic review with the checklist below.
- Watch at least one real user try the main flow when you can; fix what
  confuses them first.

## 16. Locked features — when some features are locked (premium, roles)

- Check the lock at every entry point (deep link, archive, history, back
  navigation), not only at the button that leads there. Test opening each
  locked screen directly.
- A locked **mode of a free screen** counts too (an archive day opens the
  same play screen as today's): the screen checks the mode. Test it the way
  a link arrives, with the lock on.
- Server-side rules for paid features: `SECURITY.md` §1 and §11.

## 17. Pictures with things in them — when drawing or generating game art, a scene, an illustration, an icon or a mockup with figures

- Before drawing or generating a picture with things in it (game art, a
  scene, a mockup with figures), take an inventory. Count each kind of
  object, and write down where each one stands: on its own (position,
  size) and relative to the others (on what ground, in front of or behind
  what, how far from water and the frame's edge). With a reference
  picture, take its inventory first.
- Place things by logic, as they would stand in the world:
  - nothing stands in water unless it floats or wades;
  - solid things don't stand on each other's footprints;
  - a figure is never drawn on top of a tent, a wall or a house, nor
    behind one and visible through it: what is in front hides what is
    behind, fully;
  - people and animals stand on open ground, clear of fires.
- **Before matching a reference look,** find out how the reference was
  made (its notes, the asset register, the commit) and say so. Don't
  assume it was made the way you plan to make yours.
- **Samples first:** show the method on one subject, in the real screen,
  before making every variant (every stage, age or size). The user picks.
- **Describe a scene as a place, not as screen positions.** Give every
  object a position on the ground (or in 3D), a footprint and a height, and
  project everything through one camera. Then:
  - draw back to front from one depth-sorted list of all objects, never
    "all of one kind, then all of another" (people end up on top of the
    tents they stand behind);
  - draw anything that moves (flames, smoke) between the layer behind it
    and the layer in front of it, never on top of the finished picture;
  - take light and shadow from real distances: light falls off with
    distance, and a shadow is where something blocks the light.
- **Prefer a method that is right by construction** when realism matters:
  a renderer that sorts by depth and lights the scene. A hand-placed 2D
  picture needs every check below.
- **The image script checks what it can (the placement rules above
  included) and stops on a problem, naming the object:**
  - objects standing in water, off the ground, cut by the frame, or inside
    the screen areas the UI covers (a HUD, panels);
  - footprints that overlap, tested on the shape actually painted (a
    building's rectangle, not a circle round it);
  - draw order that is not back to front;
  - a figure or a light source (a fire, a lamp) mostly hidden behind
    something nearer (a head peeking past an edge, or a glow with no fire,
    reads as an error even when the depth is right): each one is clearly
    in view or not placed there. Check it both ways: when the hidden thing
    is placed, and when something is placed in front of it later;
  - the number of objects each variant should have.

  It runs the check for every variant before painting anything. Each run
  first feeds every check a known defect (an object in the water, one
  inside another, a reversed draw order) and stops if one passes: a check
  fed constant values passes everything and looks the same as a good
  result. A check written for a first draft goes stale when sizes or
  positions change; keep it computed from the real sizes. After
  rendering, count again on the image.
- **Look closely:** the script also saves full-size crops of every busy
  area (where objects meet) for every variant. Look at each one; a
  scaled-down contact sheet hides overlaps (§15: full size and shown size).
- When a colour looks wrong, measure the pixels before changing it: it may
  only be the contrast with what is around it.
- **Reproducible:** fixed seeds; the scene code and the script live in the
  repo, with the command and measured run time in the script's header.
  The same command makes the same picture.
- **Loops:** every moving part completes a whole number of cycles per loop,
  so the last frame meets the first. "Slow" means a long loop and small
  movements. With Reduce Motion on, show the still picture.
- **Size:** measure one variant in the final format and multiply by the
  number of variants before choosing between full animated frames and a
  still plus a few moving layers.
- **A third-party renderer or generator:** read what you run (at least scan
  it for network and process calls), pin the exact version, and make the
  script refuse any other version. A model or service that generates
  images: `LEGAL.md` §4.

## 18. Android home-screen features — when building a widget, picture-in-picture or a live update

- Read the Android design guide's page for that feature first
  (developer.android.com/design/ui/mobile/guides, Home screen and Widgets)
  and follow it; these rules don't cover them.

---

## 19. AI-generated art and UI — before choosing how to make them

- Before deciding on, or proposing, any AI-generated art or UI (game art,
  maps, scenes, icons, screens), tell the user the whole workflow and
  process first, and analyse its risks. The user chooses; nothing is
  generated or built for the approach until then. Cover:
  - **The steps,** start to finish: what is generated, by which tool, from
    which prompt or reference, who runs it, and what the agent does with
    the result.
  - **How much generation:** how many images now, and how many more each
    time the content grows (per level, age, region, state or variant).
    Say whether it grows with the content, and how many re-rolls to expect.
  - **The finished look:** how the art will look in the product as a
    whole, at the sizes and zoom the player sees, with every state shown
    (empty, partly done, full).
  - **Props placed on the image:** whether anything is pasted or drawn on
    top of a generated picture at run time (buildings, figures, icons).
    Pasted props rarely match a painted image's light, style and
    perspective: say so, and how the plan avoids or handles it.
  - **Post-processing:** every step needed after generation (cleaning
    text or artefacts, cropping, aligning versions, masks, colour
    matching, compression, scaling for screens), and which of them are
    by hand.
  - **Changing it later:** what a change after the art is made costs: a
    forest moved, a colour changed, a building swapped, a new area or
    state. Say whether it means redoing the whole image and every version
    or state made from it, or only that part, and how the part is redone
    (a local edit or inpaint, a mask, a re-cut), with the number of images
    and the checks each change needs. Prefer a workflow where a change
    stays local; content will change as the product grows.
  - **Risks:** what can go wrong and how it is caught (the tool moves
    things between edits, paints text, the style drifts between images,
    the resolution is too low for zoom, licence or likeness questions:
    `LEGAL.md`), each with the check that would catch it.
- Give the options side by side (at least the AI route and a simpler
  one), with this analysis for each and a recommendation.
- Test the riskiest step on one small sample before committing to the
  whole set.

## Review checklist (for the reviewer and before a release)

Based on Nielsen's 10 heuristics plus the states:

1. **Status:** can the user always tell what's happening (feedback within
   ~100 ms, progress for slow actions)?
2. **Real-world match:** does the screen use the user's words and a natural
   order?
3. **Control:** can the user undo, cancel, go back, and never get trapped?
4. **Consistency:** does it look and work like the rest of the product and
   the platform?
5. **Error prevention:** are mistakes prevented, and destructive actions
   confirmed or undoable?
6. **Recognition:** are options visible, so nothing has to be remembered?
7. **Efficiency:** are there defaults, shortcuts, and few steps for frequent
   tasks?
8. **Minimalism:** does each screen have one clear primary action and nothing
   extra?
9. **Error recovery:** do messages say what happened and how to fix it, with
   input kept?
10. **Help:** are rules or help reachable when needed?
11. **States:** are loading, empty, error, offline and success all designed?
12. **Accessibility:** are contrast, labels, large text, targets of 44/48 and
    Reduce Motion all covered?
13. **Android:** edge to edge with nothing tappable under the system bars or
    in the gesture areas, and back and up behaving as §5 says?
14. **Motion:** was every new or changed animation (spec or code) reviewed
    with `review-animations` (§5), and its findings fixed or answered?
15. **Made images:** does the image script check layout and draw order for
    every variant, and were full-size crops looked at (§17)?
