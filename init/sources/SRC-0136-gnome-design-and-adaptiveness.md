# SRC-0136: GNOME design principles and adaptiveness

Status: complete
Source tier: official platform design documentation
Publisher: GNOME Project
Version or publication date: main snapshot at commit
97028eac37922e787cad5796215f7e986451883a (2026-06-20); no repository tags
Accessed: 2026-08-07
URLs:

- https://gitlab.gnome.org/Teams/Websites/developer.gnome.org-hig/-/blob/97028eac37922e787cad5796215f7e986451883a/README.md
- https://gitlab.gnome.org/Teams/Websites/developer.gnome.org-hig/-/blob/97028eac37922e787cad5796215f7e986451883a/source/index.rst
- https://gitlab.gnome.org/Teams/Websites/developer.gnome.org-hig/-/blob/97028eac37922e787cad5796215f7e986451883a/source/principles.rst
- https://gitlab.gnome.org/Teams/Websites/developer.gnome.org-hig/-/blob/97028eac37922e787cad5796215f7e986451883a/source/guidelines/adaptive.rst
- https://gitlab.gnome.org/Teams/Websites/developer.gnome.org-hig/-/blob/97028eac37922e787cad5796215f7e986451883a/source/guidelines/accessibility.rst
- https://gitlab.gnome.org/Teams/Websites/developer.gnome.org-hig/-/blob/97028eac37922e787cad5796215f7e986451883a/source/guidelines/ui-styling.rst
- https://gitlab.gnome.org/Teams/Websites/developer.gnome.org-hig/-/blob/97028eac37922e787cad5796215f7e986451883a/source/guidelines/typography.rst
- https://developer.gnome.org/hig/principles.html
- https://developer.gnome.org/hig/guidelines/adaptive.html

## Relevance

GNOME's design guidance covers Linux desktop conventions, inclusive behavior,
and layout adaptation from constrained to large surfaces. It provides a second
platform design reference for Fenestra's own control library and mobile-aware
architecture.

## Documented facts

- GNOME treats inclusion across abilities, cultures, device form factors, and
  technical experience as a design principle.
- Its guidance covers controls, input, keyboard, accessibility, styling,
  typography, navigation, windows, feedback, and notifications as related
  interface concerns.
- Adaptive interfaces are expected to preserve functionality across narrow and
  large widths, including phone and split-screen shapes.
- The guidance recommends beginning with the most constrained environment and
  using established patterns and widgets that already account for adaptation.
- Container proportions and content structure must remain usable across window
  sizes rather than relying on user-managed resizing.

## Inferences for Fenestra

- Platform adaptation includes structure, input, content hierarchy, and layout;
  changing colors or control outlines alone is insufficient.
- Desktop-first implementation can still version narrow-width, coarse-input,
  text-scale, and reflow fixtures now without promising a mobile backend.
- Linux design input should not be reduced to copying one desktop's pixels;
  Fenestra needs explicit environment inputs and its own consistent identity.

## Limitations

- The HIG targets GNOME applications and does not define behavior for KDE,
  wlroots compositors, X11 window managers, or Windows.
- Design guidance is not a renderer, widget implementation, accessibility test,
  or measured user study for Fenestra.
- The snapshot is a dated design reference, not an eternal GNOME contract;
  future comparison runs must pin their own exact commit.

## Follow-up

- Include narrow-width and adaptive control layouts in EXP-0009 and EXP-0010.
- Compare GNOME, Windows, and Fenestra conventions as declared inputs rather
  than selecting one platform as a universal visual oracle.
