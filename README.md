# VanSetu Portal

Independent forest, environment and development information portal.

## Stack
- Static HTML/CSS/JavaScript hosted on Render Static Sites
- Supabase Auth + Postgres Data API
- Public notices, tenders, recruitment and projects
- Citizen enquiry form
- Admin login, content publishing and enquiry review

## Supabase
Project: `pmubxnhjmyykblcddpyf`

The database tables are:
- `portal_content`
- `enquiries`
- `portal_admins`

RLS is enabled. The browser uses only the Supabase publishable key; never add a service-role or secret key to this repository.

## First admin setup
1. In Supabase Dashboard > Authentication > Users, create/invite the intended administrator.
2. Copy that user's UUID.
3. In SQL Editor run:
   `insert into public.portal_admins(user_id) values ('USER-UUID-HERE');`
4. Admin signs in at the Admin Panel on the site using that Auth account.

## Important
VanSetu is an independent portal and is not an official government website. Do not publish unverified government notices, tenders, job vacancies, logos or contact details. Confirm official information with the relevant department before publishing.
