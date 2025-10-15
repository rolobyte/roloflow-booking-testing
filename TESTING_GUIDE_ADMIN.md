# RoloFlow Booking Plugin - Admin Testing Guide

**Version:** 1.0.2 Beta  
**Role:** Administrator  
**Access Level:** Full system access

---

## Table of Contents
1. [Initial Setup](#initial-setup)
2. [Services Management](#services-management)
3. [Employee Management](#employee-management)
4. [Schedule Management](#schedule-management)
5. [Holidays Management](#holidays-management)
6. [Add-ons Management](#add-ons-management)
7. [Packages Management](#packages-management)
8. [Bookings Management](#bookings-management)
9. [Custom Fields](#custom-fields)
10. [Email Templates](#email-templates)
11. [Reports](#reports)
12. [Settings Configuration](#settings-configuration)
13. [Frontend Booking Form Testing](#frontend-booking-form-testing)

---

## Initial Setup

### Prerequisites
- WordPress 5.0 or higher installed
- PHP 7.4 or higher
- Administrator account credentials
- Plugin activated

### First Login Steps
1. Log in to WordPress admin dashboard
2. Navigate to **RoloFlow** in the left sidebar
3. Verify all menu items are visible:
   - Dashboard
   - Bookings
   - Services
   - Employees
   - Schedule
   - Holidays
   - Add-ons
   - Packages
   - Custom Fields
   - Reports
   - Email Templates
   - Settings

---

## Services Management

### Test: Create a New Service
1. Navigate to **RoloFlow → Services**
2. Click **Add New Service** button
3. Fill in service details:
   - **Name:** "Haircut"
   - **Description:** "Professional haircut service"
   - **Duration:** 60 (minutes)
   - **Price:** 50.00
   - **Buffer Time:** 15 (minutes)
   - **Status:** Active (checked)
4. Click **Save Service**
5. **Expected Result:** Success message appears, service listed in table

### Test: Edit Existing Service
1. Click **Edit** button on any service
2. Modify the price (e.g., change from 50.00 to 55.00)
3. Click **Update Service**
4. **Expected Result:** Service updated, new price displayed

### Test: Delete Service
1. Click **Delete** button on a service (not assigned to employees)
2. Confirm deletion in popup
3. **Expected Result:** Service removed from list

### Test: Service Validation
1. Try creating a service without a name
2. **Expected Result:** Error message "Service name is required"
3. Try creating a service with duration = 0
4. **Expected Result:** Error message about invalid duration

---

## Employee Management

### Test: Create Employee User
1. Navigate to **RoloFlow → Employees**
2. Click **Add New Employee** button
3. Fill in employee details:
   - **Username:** "john_stylist"
   - **Email:** "john@example.com"
   - **First Name:** "John"
   - **Last Name:** "Smith"
   - **Password:** (generate strong password)
   - **Role:** Employee (should be auto-selected)
4. Click **Create Employee**
5. **Expected Result:** Employee created successfully

### Test: Assign Services to Employee
1. In the employees list, click **Assign Services** for John Smith
2. Select services from the checklist:
   - ☑ Haircut
   - ☑ Hair Coloring
3. Click **Save Assignments**
4. **Expected Result:** Services assigned, displayed in employee row

### Test: View Employee Details
1. Click **View** button on an employee
2. **Expected Result:** Modal shows:
   - Employee name
   - Email
   - Assigned services
   - Current schedule
   - Upcoming bookings

### Test: Deactivate Employee
1. Click **Deactivate** on an employee
2. Confirm action
3. **Expected Result:** Employee marked as inactive, not available for new bookings

---

## Schedule Management

### Test: Set Employee Availability
1. Navigate to **RoloFlow → Schedule**
2. Select employee from dropdown: "John Smith"
3. Click **Add Availability**
4. Configure Monday schedule:
   - **Day:** Monday
   - **Start Time:** 09:00
   - **End Time:** 17:00
   - **Active:** Yes
5. Click **Save Availability**
6. **Expected Result:** Monday schedule saved and displayed

### Test: Set Multiple Days
1. Repeat above for Tuesday through Friday
2. Set different hours for Saturday (10:00 - 14:00)
3. Leave Sunday empty (day off)
4. **Expected Result:** Full week schedule displayed in table

### Test: Edit Availability
1. Click **Edit** on Monday's schedule
2. Change end time to 18:00
3. Click **Update**
4. **Expected Result:** Updated time displayed

### Test: Delete Availability
1. Click **Delete** on Saturday's schedule
2. Confirm deletion
3. **Expected Result:** Saturday removed from schedule

### Test: Time-Off Request (Admin Approval)
1. Navigate to **Time-Off Requests** tab
2. View pending requests from employees
3. Click **Approve** on a request
4. **Expected Result:** Request status changes to "Approved"
5. Click **Reject** on another request
6. **Expected Result:** Request status changes to "Rejected"

---

## Holidays Management

### Test: Create One-Time Holiday
1. Navigate to **RoloFlow → Holidays**
2. Click **Add Holiday**
3. Fill in details:
   - **Name:** "Office Renovation Day"
   - **Date:** (select future date)
   - **Recurring:** No
   - **Description:** "Office closed for renovations"
4. Click **Save Holiday**
5. **Expected Result:** Holiday created, no bookings allowed on this date

### Test: Create Recurring Holiday
1. Click **Add Holiday**
2. Fill in details:
   - **Name:** "Christmas Day"
   - **Date:** December 25, 2025
   - **Recurring:** Yes
   - **Description:** "Annual Christmas holiday"
3. Click **Save Holiday**
4. **Expected Result:** Holiday recurs every December 25

### Test: Edit Holiday
1. Click **Edit** on a holiday
2. Change description
3. Click **Update Holiday**
4. **Expected Result:** Holiday updated

### Test: Delete Holiday
1. Click **Delete** on a holiday
2. Confirm deletion
3. **Expected Result:** Holiday removed, dates become available

---

## Add-ons Management

### Test: Create Add-on
1. Navigate to **RoloFlow → Add-ons**
2. Click **Add New Add-on**
3. Fill in details:
   - **Name:** "Deep Conditioning Treatment"
   - **Description:** "Intensive hair conditioning"
   - **Price:** 25.00
   - **Duration:** 15 (minutes)
   - **Status:** Active
4. Click **Save Add-on**
5. **Expected Result:** Add-on created, available in booking form

### Test: Edit Add-on
1. Click **Edit** on an add-on
2. Change price to 30.00
3. Click **Update Add-on**
4. **Expected Result:** Price updated

### Test: Deactivate Add-on
1. Click **Deactivate** on an add-on
2. **Expected Result:** Add-on no longer appears in booking form

### Test: Delete Add-on
1. Click **Delete** on an add-on
2. Confirm deletion
3. **Expected Result:** Add-on removed from system

---

## Packages Management

### Test: Create Service Package
1. Navigate to **RoloFlow → Packages**
2. Click **Add New Package**
3. Fill in details:
   - **Name:** "Complete Makeover Package"
   - **Description:** "Haircut + Coloring + Styling"
   - **Price:** 120.00 (discounted from individual prices)
   - **Services:** Select multiple services:
     - ☑ Haircut
     - ☑ Hair Coloring
     - ☑ Hair Styling
   - **Add-ons:** (optional) Select available add-ons
   - **Status:** Active
4. Click **Save Package**
5. **Expected Result:** Package created with calculated savings displayed

### Test: View Package Details
1. Click **View** on a package
2. **Expected Result:** Modal shows:
   - Package name and description
   - Included services
   - Included add-ons
   - Total duration
   - Regular price vs package price
   - Savings amount

### Test: Edit Package
1. Click **Edit** on a package
2. Add another service to the package
3. Adjust package price
4. Click **Update Package**
5. **Expected Result:** Package updated with new services and price

### Test: Assign Employees to Package
1. In package list, click **Assign Employees**
2. Select employees who can perform all services in the package
3. Click **Save Assignments**
4. **Expected Result:** Only assigned employees available for this package

---

## Bookings Management

### Test: View All Bookings
1. Navigate to **RoloFlow → Bookings**
2. **Expected Result:** Table displays all bookings with:
   - Booking number
   - Customer name
   - Service/Package
   - Employee
   - Date and time
   - Status badge (color-coded)
   - Payment status badge

### Test: Filter Bookings by Status
1. Click **Status** dropdown
2. Select "Confirmed"
3. **Expected Result:** Only confirmed bookings displayed
4. Test other statuses: Pending, Cancelled, Completed, No Show

### Test: Filter Bookings by Date
1. Select date range using date pickers
2. Click **Apply Filter**
3. **Expected Result:** Only bookings within date range shown

### Test: View Booking Details
1. Click **View** on any booking
2. **Expected Result:** Modal displays:
   - Customer information
   - Service/package details
   - Employee assigned
   - Appointment date and time
   - Add-ons selected
   - Total price
   - Payment status
   - Payment method
   - Booking notes
   - Terms acceptance status

### Test: Cancel Booking (Admin)
1. Click **Cancel** on a confirmed booking
2. Enter cancellation reason
3. Confirm cancellation
4. **Expected Result:**
   - Booking status changes to "Cancelled"
   - Email notification sent to customer
   - Time slot becomes available again

### Test: Create Manual Booking (Admin)
1. Click **Add New Booking** button
2. Fill in booking form:
   - Select service or package
   - Select employee
   - Select date (from available dates)
   - Select time slot
   - Enter customer details
   - Select add-ons (if applicable)
   - Choose payment method
3. Click **Create Booking**
4. **Expected Result:** Booking created, confirmation email sent

### Test: Edit Booking
1. Click **Edit** on a booking
2. Change appointment time to different available slot
3. Click **Update Booking**
4. **Expected Result:** Booking updated, notification sent

---

## Custom Fields

### Test: Create Text Field
1. Navigate to **RoloFlow → Custom Fields**
2. Click **Add Custom Field**
3. Configure field:
   - **Field Name:** "Special Requests"
   - **Field Type:** Text
   - **Required:** No
   - **Display Order:** 1
   - **Status:** Active
4. Click **Save Field**
5. **Expected Result:** Field appears in booking form

### Test: Create Dropdown Field
1. Click **Add Custom Field**
2. Configure field:
   - **Field Name:** "How did you hear about us?"
   - **Field Type:** Select
   - **Options:** (add multiple)
     - Google Search
     - Social Media
     - Friend Referral
     - Advertisement
   - **Required:** Yes
   - **Display Order:** 2
3. Click **Save Field**
4. **Expected Result:** Dropdown appears in booking form

### Test: Create Checkbox Field
1. Click **Add Custom Field**
2. Configure field:
   - **Field Name:** "Newsletter Subscription"
   - **Field Type:** Checkbox
   - **Required:** No
   - **Display Order:** 3
4. Click **Save Field**
5. **Expected Result:** Checkbox appears in booking form

### Test: Reorder Fields
1. Use drag-and-drop to reorder custom fields
2. **Expected Result:** Fields display in new order on booking form

### Test: Deactivate Field
1. Click **Deactivate** on a custom field
2. **Expected Result:** Field no longer appears in booking form

---

## Email Templates

### Test: View Email Templates
1. Navigate to **RoloFlow → Email Templates**
2. **Expected Result:** Card-based layout showing:
   - Booking Confirmation
   - Booking Reminder
   - Booking Cancellation
   - Booking Rescheduled
   - Time-off Request Approved
   - Time-off Request Rejected

### Test: Edit Confirmation Email
1. Click **Edit** on "Booking Confirmation" template
2. Modify subject line: "Your Appointment is Confirmed!"
3. Edit email body with placeholders:
   ```
   Hi {customer_name},
   
   Your appointment has been confirmed!
   
   Booking Details:
   - Service: {service_name}
   - Employee: {employee_name}
   - Date: {appointment_date}
   - Time: {appointment_time}
   - Total: ${total_price}
   
   Booking Number: {booking_number}
   
   Thank you for choosing {site_name}!
   ```
4. Click **Save Template**
5. **Expected Result:** Template saved, preview updated

### Test: Preview Email Template
1. Click **Preview** on any template
2. **Expected Result:** Modal shows email with sample data filled in

### Test: Toggle Template Status
1. Click **Deactivate** on a template
2. **Expected Result:** Template disabled, emails not sent
3. Click **Activate** to re-enable
4. **Expected Result:** Template active again

### Test: Available Placeholders
Verify these placeholders work in templates:
- `{booking_number}` - Booking reference number
- `{customer_name}` - Customer full name
- `{customer_email}` - Customer email
- `{customer_phone}` - Customer phone
- `{service_name}` - Service or package name
- `{employee_name}` - Employee name
- `{appointment_date}` - Formatted date
- `{appointment_time}` - Formatted time
- `{total_price}` - Total amount
- `{site_name}` - Website name
- `{site_url}` - Website URL

---

## Reports

### Test: View Dashboard Statistics
1. Navigate to **RoloFlow → Dashboard**
2. **Expected Result:** Dashboard displays:
   - Total bookings (current month)
   - Revenue (current month)
   - Upcoming appointments (today/this week)
   - Recent bookings list
   - Quick stats cards

### Test: Generate Revenue Report
1. Navigate to **RoloFlow → Reports**
2. Select **Revenue Report**
3. Choose date range (e.g., Last 30 days)
4. Click **Generate Report**
5. **Expected Result:** Report shows:
   - Total revenue
   - Revenue by service
   - Revenue by employee
   - Payment method breakdown
   - Chart visualization

### Test: Generate Bookings Report
1. Select **Bookings Report**
2. Choose date range
3. Click **Generate Report**
4. **Expected Result:** Report shows:
   - Total bookings
   - Bookings by status
   - Bookings by service
   - Bookings by employee
   - Conversion rate

### Test: Export Report
1. Generate any report
2. Click **Export to CSV** button
3. **Expected Result:** CSV file downloads with report data

---

## Settings Configuration

### Test: General Settings
1. Navigate to **RoloFlow → Settings**
2. Configure **General Settings**:
   - **Business Name:** "Your Salon Name"
   - **Time Zone:** (select your timezone)
   - **Date Format:** MM/DD/YYYY
   - **Time Format:** 12-hour
   - **Currency:** USD
   - **Currency Symbol:** $
   - **Buffer Time:** 15 minutes
   - **Cancellation Deadline:** 24 hours
3. Click **Save Settings**
4. **Expected Result:** Settings saved successfully

### Test: Email Settings
1. Scroll to **Email Settings** section
2. Configure:
   - **From Name:** "Your Salon"
   - **From Email:** "bookings@yoursalon.com"
   - **Reply-To Email:** "info@yoursalon.com"
   - **Reminder Hours:** 24 (hours before appointment)
3. Click **Save Settings**
4. **Expected Result:** Email settings saved

### Test: Payment Gateway - Stripe
1. Scroll to **Payment Settings** section
2. Enable **Stripe** payment gateway
3. Configure Stripe:
   - **Mode:** Test Mode
   - **Publishable Key:** (enter test key from Stripe dashboard)
   - **Secret Key:** (enter test secret key)
4. Click **Save Settings**
5. **Expected Result:** Stripe configured, available in booking form

### Test: Payment Gateway - PayPal
1. Enable **PayPal** payment gateway
2. Configure PayPal:
   - **Mode:** Sandbox
   - **Client ID:** (enter sandbox client ID)
   - **Client Secret:** (enter sandbox secret)
3. Click **Save Settings**
4. **Expected Result:** PayPal configured, available in booking form

### Test: Booking Form Settings
1. Configure **Booking Form Settings**:
   - **Form Style:** Popup (default)
   - **Show Service Images:** Yes
   - **Show Employee Photos:** Yes
   - **Address Field:** Required
   - **Phone Field:** Required
   - **Terms & Conditions Text:** (enter custom text)
   - **Cancellation Policy:** (enter policy text)
2. Click **Save Settings**
3. **Expected Result:** Booking form reflects new settings

---

## Frontend Booking Form Testing

### Test: Add Booking Form to Page (Inline)
1. Navigate to **Pages → Add New** in WordPress
2. Create a new page: "Book Appointment"
3. Add shortcode to page content:
   ```
   [roloflow_booking]
   ```
4. Publish the page
5. View the page on frontend
6. **Expected Result:** Inline booking form displays on the page

### Test: Add Booking Form to Page (Popup)
1. Create another page or edit existing
2. Add shortcode with popup style:
   ```
   [roloflow_booking style="popup" button_text="Book Now" button_class="btn btn-primary"]
   ```
3. Publish the page
4. View the page on frontend
5. **Expected Result:** "Book Now" button displays
6. Click the button
7. **Expected Result:** Popup modal opens with booking form

### Test: Complete Booking Flow - Service
1. Open booking form (inline or popup)
2. **Step 1 - Select Service:**
   - Verify all active services display
   - Verify service details (name, price, duration) are correct
   - Select "Haircut" service
   - Click **Next**
3. **Step 2 - Select Employee:**
   - Verify only employees assigned to "Haircut" display
   - Verify employee names display correctly
   - Select "John Smith"
   - Click **Next**
4. **Step 3 - Select Add-ons (if available):**
   - Verify active add-ons display
   - Select "Deep Conditioning Treatment"
   - Verify price updates with add-on
   - Click **Next**
5. **Step 4 - Select Date & Time:**
   - Verify calendar displays current month
   - Verify holidays are grayed out
   - Verify past dates are disabled
   - Verify dates within 24 hours are disabled
   - Select an available date
   - Verify time slots load for selected date
   - Verify booked slots are not available
   - Select an available time slot
   - Click **Next**
6. **Step 5 - Enter Details:**
   - Fill in customer information:
     - **Name:** "Jane Doe"
     - **Email:** "jane@example.com"
     - **Phone:** "555-1234"
     - **Address:** "123 Main St" (if required)
   - Fill in custom fields (if any)
   - Add notes (optional)
   - Verify booking summary displays:
     - Service name
     - Employee name
     - Date and time
     - Add-ons
     - Total price
   - Click **Next**
7. **Step 6 - Confirmation:**
   - Review all booking details
   - Read terms and conditions
   - Check "I accept the terms and conditions"
   - Click **Next**
8. **Step 7 - Payment:**
   - Select payment method: "Pay on Location"
   - Click **Complete Booking**
   - **Expected Result:**
     - Success message displays
     - Booking confirmation shown
     - Booking number generated
     - Calendar links available (Google, Apple, Outlook, Yahoo)
     - Confirmation email sent to customer
     - Booking appears in admin dashboard

### Test: Complete Booking Flow - Package
1. Open booking form
2. **Step 1 - Select Service:**
   - Switch to **Packages** tab
   - Verify all active packages display
   - Verify package details (services included, price, savings)
   - Select "Complete Makeover Package"
   - Click **Next**
3. **Step 2 - Select Employee:**
   - Verify only employees who can perform ALL services in package display
   - Select employee
   - Click **Next**
4. **Step 3 - Add-ons:**
   - Verify add-ons step is skipped (packages include add-ons)
   - Form proceeds directly to date/time selection
5. Continue with steps 4-8 as above
6. **Expected Result:** Package booking completed successfully

### Test: Stripe Payment Integration
1. Complete booking flow through Step 6 (Confirmation)
2. **Step 7 - Payment:**
   - Select payment method: "Credit Card (Stripe)"
   - Verify Stripe Elements form loads
   - Enter test card details:
     - **Card Number:** 4242 4242 4242 4242
     - **Expiry:** 12/25
     - **CVC:** 123
     - **ZIP:** 12345
   - Click **Complete Booking**
   - **Expected Result:**
     - Payment processes successfully
     - Booking created with "Paid" status
     - Payment ID stored in booking record
     - Confirmation displayed

### Test: Stripe Payment - Declined Card
1. Complete booking flow to payment step
2. Enter declined test card: 4000 0000 0000 0002
3. Click **Complete Booking**
4. **Expected Result:**
   - Error message displays: "Your card was declined"
   - Booking not created
   - User can try again with different card

### Test: Stripe Payment - 3D Secure
1. Complete booking flow to payment step
2. Enter 3D Secure test card: 4000 0027 6000 3184
3. Click **Complete Booking**
4. **Expected Result:**
   - 3D Secure authentication modal appears
   - Complete authentication
   - Payment processes successfully

### Test: Calendar Integration
1. Complete a booking successfully
2. On confirmation page, verify calendar links:
   - **Google Calendar** - Click link
     - **Expected Result:** Opens Google Calendar with event pre-filled
   - **Apple Calendar** - Click link
     - **Expected Result:** Downloads .ics file
   - **Outlook Calendar** - Click link
     - **Expected Result:** Opens Outlook with event
   - **Yahoo Calendar** - Click link
     - **Expected Result:** Opens Yahoo Calendar with event

### Test: Form Validation
1. Open booking form
2. Try to proceed without selecting service
3. **Expected Result:** Error message "Please select a service"
4. Select service and employee
5. Try to proceed without selecting date
6. **Expected Result:** Error message "Please select a date and time"
7. Select date and time
8. Try to proceed without entering name
9. **Expected Result:** Error message "Name is required"
10. Enter invalid email format
11. **Expected Result:** Error message "Please enter a valid email"

### Test: 24-Hour Booking Restriction
1. Open booking form
2. Select service and employee
3. On date/time selection:
   - Verify today's date is disabled if current time is past business hours
   - Verify tomorrow's date shows only time slots 24+ hours from now
   - Select a date 2 days from now
   - Verify all time slots are available (within business hours)
4. **Expected Result:** Cannot book within 24 hours of current time

### Test: Booking Form on Mobile
1. Open booking form on mobile device or resize browser to mobile width
2. Complete full booking flow
3. **Expected Result:**
   - Form is responsive and usable
   - All steps display correctly
   - Buttons are tappable
   - Calendar is mobile-friendly
   - Payment form works on mobile

### Test: Multiple Booking Forms on Same Page
1. Create a page with both shortcodes:
   ```
   [roloflow_booking]
   
   [roloflow_booking style="popup" button_text="Quick Book"]
   ```
2. View page on frontend
3. Test inline form - complete a booking
4. Test popup form - complete another booking
5. **Expected Result:** Both forms work independently without conflicts

---

## Admin Testing Checklist

### Initial Setup
- [ ] Plugin activated successfully
- [ ] All menu items visible
- [ ] No PHP errors in debug log
- [ ] Database tables created

### Services
- [ ] Create service
- [ ] Edit service
- [ ] Delete service
- [ ] Validation works

### Employees
- [ ] Create employee user
- [ ] Assign services
- [ ] View employee details
- [ ] Deactivate employee

### Schedule
- [ ] Set availability for all days
- [ ] Edit availability
- [ ] Delete availability
- [ ] Approve time-off requests
- [ ] Reject time-off requests

### Holidays
- [ ] Create one-time holiday
- [ ] Create recurring holiday
- [ ] Edit holiday
- [ ] Delete holiday

### Add-ons
- [ ] Create add-on
- [ ] Edit add-on
- [ ] Deactivate add-on
- [ ] Delete add-on

### Packages
- [ ] Create package
- [ ] View package details
- [ ] Edit package
- [ ] Assign employees to package

### Bookings
- [ ] View all bookings
- [ ] Filter by status
- [ ] Filter by date
- [ ] View booking details
- [ ] Cancel booking
- [ ] Create manual booking
- [ ] Edit booking

### Custom Fields
- [ ] Create text field
- [ ] Create dropdown field
- [ ] Create checkbox field
- [ ] Reorder fields
- [ ] Deactivate field

### Email Templates
- [ ] Edit confirmation email
- [ ] Preview template
- [ ] Toggle template status
- [ ] Test placeholders

### Reports
- [ ] View dashboard stats
- [ ] Generate revenue report
- [ ] Generate bookings report
- [ ] Export report to CSV

### Settings
- [ ] Configure general settings
- [ ] Configure email settings
- [ ] Configure Stripe payment
- [ ] Configure PayPal payment
- [ ] Configure booking form settings

### Frontend Booking Form
- [ ] Add inline form to page
- [ ] Add popup form to page
- [ ] Complete service booking
- [ ] Complete package booking
- [ ] Test Stripe payment
- [ ] Test declined card
- [ ] Test 3D Secure
- [ ] Test calendar integration
- [ ] Test form validation
- [ ] Test 24-hour restriction
- [ ] Test mobile responsiveness
- [ ] Test multiple forms on page

---

## Common Issues & Troubleshooting

### Issue: Booking form not displaying
**Solution:** 
- Verify shortcode syntax is correct
- Check if JavaScript errors in browser console
- Ensure plugin is activated

### Issue: Payment not processing
**Solution:**
- Verify Stripe/PayPal API keys are correct
- Check if test mode is enabled for testing
- Review browser console for errors

### Issue: Emails not sending
**Solution:**
- Check WordPress email configuration
- Verify email templates are active
- Test with SMTP plugin if needed

### Issue: Time slots not showing
**Solution:**
- Verify employee has availability set for that day
- Check if date is a holiday
- Ensure service duration fits within available time

---

**Testing Complete!** All admin features have been thoroughly tested.
