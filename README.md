# DMCA Copyright Claim Manager

DMCA Copyright Claim Manager is an Invision Community application by Deschutes Design Group LLC for receiving and processing copyright infringement (DMCA) claims. Rights holders file a claim through a guided front-end form that lists the infringing community URLs. Administrators then review each claim in the AdminCP and approve, deny, or put it on hold. Approving a claim deletes the reported content, records a copyright strike against each infringing member, and can issue a warning and apply penalties automatically.

## Features

- Front-end "File a Claim" navigation item and a three-step claim wizard: an FAQ the claimant must acknowledge, the claim form, and a final steps page.
- Claim form that collects the claimant's name, the copyright holder, email, title, company, phone, address, up to 50 infringing URLs, a description of the copyrighted work, acceptance of terms, and an electronic signature.
- URL validation against community content. Forum topics and posts, and Gallery images and albums, are supported.
- AdminCP claim management with approve, on hold, deny, and delete actions, each with an editable message sent to the claimant.
- Copyright strike tracking per member, with separate first, second, and third strike notifications.
- Optional secondary group assignment when a member receives a third strike.
- Optional warnings on approved claims using a chosen warning reason, with optional acknowledgement, posting restriction, and content moderation periods.
- Notifications to the claimant, the infringing members, and a configurable group of administrators when a claim is submitted.
- Copyright infringement tab and chart on the member's AdminCP profile, plus a claim history page.
- Optional automatic approval, and removal of the reported content, for claims left in the Submitted status for a set number of days (run by a daily task).

## Requirements

- Invision Community 4 (the app uses the 4.x application and hook system).
- PHP 8.0 or later.
- Forums and/or Gallery, for the content types that can be reported.

## Installation

1. Get the application from Deschutes Design Group LLC.
2. In the AdminCP, go to **System > Site Features > Applications** and install the application's `.tar` file.

## Configuration

In the AdminCP, go to **DMCA Manager > System > Settings**:

- **Claims Management**
  - **Automatic Claim Deletion**: the number of days after which claims still in the Submitted status are approved automatically and the reported content is removed.
  - **Infringing Group**: the group or groups a member is added to on their third strike.
  - **Warnings**: enable warnings, require acknowledgement, set posting restriction and content moderation periods, and choose the warning reason.
- **Claim Form**: the claim introduction, the FAQ shown before the form, and the final steps shown after submission.
- **Admin Notifications**: the group or groups notified when a new claim is submitted.
- **Claimant Notifications**: the messages sent to claimants when a claim is submitted, approved, put on hold, denied, or when the content is deleted.
- **Infringing Member Notifications**: the messages sent to infringing members when a claim is filed against them and on their first, second, and third strikes.

Claims are reviewed under **DMCA Manager > System > Reports**, and all claims can be filtered by status under **DMCA Manager > System > History**.

## Support

For support, visit [https://deschutesdesigngroup.com](https://deschutesdesigngroup.com).

## License

This is source-available software, free to use. You may install and run it on your own sites and contribute improvements back through issues and pull requests. You may not copy, redistribute, resell, or use any part of it in other works without written permission from Deschutes Design Group LLC. See [LICENSE.md](LICENSE.md) for the full terms.
