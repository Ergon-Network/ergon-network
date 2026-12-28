ERGON NETWORK — SERVICES MODULE INSTALLATION

Included: services.html

WHAT THIS ADDS
- Ergon Ride: taxi / private hire and Tesla-style electric ride category
- Ergon Flights: flight-search entry point
- Ergon Beauty: barbers, hairdressers and beauty salons
- Ergon Build: construction projects, tenders and contractors
- Ergon Jobs: employment and recruitment
- Ergon Property: property sale/rent plus individual room rentals
- Responsive service cards, category filters, search, listing/request form and demo interactions

INSTALL INTO THE EXISTING GITHUB REPOSITORY
1. Download/extract this bundle.
2. Upload services.html to the root of Ergon-Network/ergon-network on GitHub.
3. In index.html, add this navigation item inside the existing <nav>:
   <a href="services.html">Services</a>
4. Optionally add a Home-page button/card linking to services.html:
   <a class="primary" href="services.html">Explore Ergon Services</a>
5. Commit the changes to the main branch. GitHub Pages should publish the new page alongside index.html.

IMPORTANT TECHNICAL STATUS
This is a front-end prototype. Search/filtering, form validation-by-browser and demo request confirmation work in the browser. It does NOT dispatch taxis, issue flight bookings, reserve salon slots, submit real job applications, create property listings on a server, process payments, or connect to ErgoScript.

PRODUCTION INTEGRATIONS REQUIRED
- Authentication, profiles, role permissions and moderation
- Database and API for listings, search, booking requests and reviews
- Maps/geocoding and licensed ride-dispatch provider; driver/vehicle verification and local private-hire compliance
- Flight inventory/search API and booking partner
- Salon availability/calendar and notification integrations
- Job and construction-project workflows, employer checks and application storage
- Property/room listing verification, viewing workflow, deposit/rent safeguards and UK legal compliance
- Payment provider, refunds/disputes, and audited ErgoScript escrow only where suitable
- Privacy policy, terms, data retention, security controls and accessibility review

Do not describe any live booking or blockchain payment as operational until the relevant provider/backend/contract has been integrated and tested.
