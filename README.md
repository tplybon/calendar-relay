# Calendar relay

A static page that finishes Google sign-in for a home wall calendar.

Google only returns sign-ins to public https addresses, and the calendar lives on a home network. This page passes Google's one-time code on to the calendar and does nothing else. It stores nothing, loads nothing from other sites, and forwards only to private home-network addresses. Redeeming the code takes the app's client secret, which only the calendar has.
