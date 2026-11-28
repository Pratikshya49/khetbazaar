# KhetBazaar

A mobile marketplace that connects farmers directly with buyers and lets farmers rent farm tools from each other, with advance payment, bidding and a handover-code confirmation.

> Final year project by Pratikshya Basnet, Herald College Kathmandu
> Supervisor: [supervisor name]
> Status: Sprint 1 (Requirements and UI/UX design)

## About the project

Farmers in Nepal often sell produce through middlemen and have little access to fair prices or to expensive farm equipment. KhetBazaar lets farmers:

- List their produce and receive bids from buyers
- Rent farm tools (such as tractors) to and from other farmers
- Receive an advance payment to secure each deal
- Confirm each transaction with a handover code

Admins verify farmers, monitor activity and flag low-rated sellers.

## Main features

- Farmer and buyer registration and login, with admin verification of farmers
- Produce listing, search and filter
- Bidding and bid comparison
- Farm tool rental with pickup or drop options
- Advance payment using the eSewa sandbox
- Handover code confirmation
- Buyer ratings and transaction records
- Admin panel for monitoring users, listings and ratings

## Tech stack

| Part | Technology |
|---|---|
| Mobile app | Flutter |
| Backend API | Node.js, Express |
| Database | MongoDB |
| Admin panel | React |
| Payment | eSewa (sandbox) |
| Design | Figma |
| Project management | Jira (Scrum, 6 sprints) |

## Folder structure

```
khetbazaar/
├── mobile/    Flutter mobile app
├── backend/   Node.js and Express REST API
├── admin/     React admin panel
├── docs/      Requirements, user stories, diagrams
└── README.md
```

## Setup instructions

Setup steps for each part will be added as development progresses.

## Project plan

| Sprint | Focus |
|---|---|
| 1 | Requirements and UI/UX design |
| 2 | Authentication and user management |
| 3 | Produce listing and marketplace |
| 4 | Bidding and farm tool rental |
| 5 | Payment and transactions |
| 6 | Handover, ratings, testing and final report |

## Documentation

- User stories: `docs/user-stories.md`
- Figma prototype: [add link]
- Database schema: [add link or image in `docs/`]
