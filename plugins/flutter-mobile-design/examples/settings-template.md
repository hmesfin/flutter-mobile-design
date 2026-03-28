---
# Design system approach
# Options: material3 | cupertino | adaptive | custom
# - material3: Material 3 with dynamic color, M3 typography, M3 components
# - cupertino: iOS-native feel with CupertinoApp, SF-style aesthetics
# - adaptive: Platform-aware -- Material on Android, Cupertino on iOS
# - custom: Fully custom design system, framework widgets as building blocks
design_system: adaptive

# Material 3 theme strategy (used when design_system includes Material)
# Options: dynamic | seed_color | custom
# - dynamic: Dynamic color from wallpaper (Android 12+), seed fallback elsewhere
# - seed_color: Generate full scheme from a single seed color
# - custom: Hand-crafted ColorScheme with explicit roles
material_theme: seed_color

# State management integration
# Options: riverpod | bloc | provider | none
# - riverpod: Riverpod 2.x with code generation, AsyncValue patterns
# - bloc: BLoC pattern with flutter_bloc
# - provider: Provider package (simpler projects)
# - none: Stateless examples, user handles state externally
state_management: riverpod

# Navigation pattern
# Options: go_router | auto_route | navigator2 | none
# - go_router: GoRouter with declarative routing, deep links, guards
# - auto_route: AutoRoute with code generation
# - navigator2: Raw Navigator 2.0 API
# - none: No navigation wiring, standalone screens/components
navigation: go_router

# Documentation lookup behavior
# Options: always | on-demand
# - always: Fetch Flutter/package docs via context7 before generating code
# - on-demand: Trust training data, use context7 for complex/unfamiliar APIs
doc_lookup: on-demand

# How adventurous should design choices be?
# Options: bold | balanced | conservative
creativity: bold

# Target platforms (list)
# Options: android, ios, web, macos, windows, linux
platforms:
  - android
  - ios

# Additional design constraints (list of strings)
# Examples:
#   - "dark mode only"
#   - "must meet WCAG AAA"
#   - "brand color #FF6B35"
#   - "no animations due to accessibility requirements"
#   - "must use company font: Acme Sans"
#   - "minimum touch target 48x48"
#   - "support landscape orientation"
#   - "RTL language support required"
constraints: []
---

# Project Design Context

Add any notes about this project's design direction, brand personality,
or specific requirements here. This content is read by the skill and
used as additional context when developing concepts.

Examples of what to put here:
- Brand guidelines or mood references
- Target audience description
- Competitor apps to differentiate from
- Specific design inspirations or references
- Platform-specific requirements (tablet support, foldables, etc.)
