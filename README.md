# Daymark Task Dashboard

A task dashboard for projects, deadlines, subtasks, and progress. Email/password accounts keep each person's workspace in Supabase so it follows them between devices.
## Plan coursework and study time

Add a course or subject, label each item as an assignment, lab, exam preparation, project, or study task, and estimate the time needed. The dashboard highlights deadlines due today or in the next seven days, estimated workload, and overdue work. Break large items into subtasks and update their progress as you go.

## Connect cloud accounts

1. Create a Supabase project.
2. In the Supabase SQL Editor, run [`supabase-setup.sql`](supabase-setup.sql). Row level security limits each signed-in person to their own workspace.
3. In Supabase Authentication settings, enable email sign-in and add the website URL to the allowed redirect URLs. If email confirmation is on, new users must confirm their address before signing in.
4. Put the project URL and publishable (or legacy `anon`) key in [`config.js`](config.js). Those two values are meant to be used by the public website. Never put a `service_role` or secret key in this project.
5. Publish the updated files on GitHub Pages.

The deployed website uses this project's public URL and publishable key. The old browser-only task list for an email is imported the first time that email creates an account, if no cloud workspace exists yet.

## Run locally

Serve the folder from a local web server and open `index.html`. Cloud login needs the same Supabase project settings and the local URL added to Supabase's allowed redirect URLs.
