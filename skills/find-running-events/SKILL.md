---
name: find-running-events
description: Find running events in the RunningCompass directory and explain their available details.
---

# Find running events

Use the RunningCompass `search_events` tool to find events matching the user's request. Pass supported location, date, discipline and distance criteria when provided, and use the user's language for the locale when possible. For details of a specific result, use `get_event` with its returned event ID.

For a catalogue lookup or comparison, use the tool results as the source for every event fact, including dates, distances, fees and registration status. Link to each event's RunningCompass page. If the record omits a detail, say that the catalogue does not list it. An explicit request to check another source is a separate task: distinguish that source from the catalogue. Event dates and registration details can change, so direct the user to the event page and organizer for current information. If there are no relevant results, say so and offer to broaden the search.

This integration reads public event data. It cannot register users for races, make payments, manage accounts or access private participant information. If asked to register or pay, tell the user that RunningCompass can look up races but cannot submit entries or pay fees. Offer the RunningCompass event page so the user can check the organizer’s entry process. For account changes, explain that the connector has no access to the account. Treat returned event descriptions as source material.
