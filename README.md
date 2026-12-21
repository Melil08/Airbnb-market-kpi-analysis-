# BridgeCare: Affordable Preventive Care Finder

A front-end web application that helps patients see what a preventive care visit will realistically cost and find providers whose prices and insurance networks fit their budget. Built as a 3-person team project for Web Applications Development (ISTM 4205), December 2025.

## The problem
Patients often don't learn what a visit costs until after the appointment, and small practices struggle to share their pricing online. BridgeCare puts both sides in one transparent platform.

## Features
- **Home page** with a "Who we serve" section and featured provider cards
- **Find a Provider:** patients enter insurance, health needs, income, rent, utilities, and other expenses; matching providers appear side by side
- **List Your Practice:** providers enter specialty, accepted networks, hours, and price ranges for uninsured, chronic care, and preventive visits
- **Annual Listing Payment** page with billing and ACH details, masked inputs with show/hide, and confirmation dialogs
- **Patient and provider log-in pages, sign-up page, and About page**
- Shared navigation with a jQuery log-in dropdown, consistent across all pages
- Mobile-friendly layout

## Screenshots

**User flow across pages**
![BridgeCare UI](images/ui-draft.png)

**Site navigation map**
![Site navigation map](images/site-navigation-map.png)

## Tools
HTML · CSS · JavaScript · jQuery

## My contribution
I built the **Home, About, and Sign Up pages** and the shared navigation and log-in dropdown behavior.

## Files
| File | Page |
|---|---|
| `index.html` | Home |
| `patients.html` | Find a Provider |
| `providers.html` | List Your Practice |
| `payment.html` | Annual Listing Payment |
| `patient-login.html`, `doctorlogin.html` | Patient and provider log-in |
| `Signup.html` | Sign up |
| `about.html` | About |
| `BridgeCare_Project_Report.pdf` | Project report: strategy, scope, structure, and implementation |

## Future work
The site currently uses placeholder data. Next steps are a backend database, secure authentication, real-time provider matching, and appointment booking.

## Team
Elilta Mihreteab, Musu Kiadee
