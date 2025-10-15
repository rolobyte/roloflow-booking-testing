# RoloFlow Booking Plugin - Employee Testing Guide

**Version:** 1.0.2 Beta  
**Role:** Employee (roloflow_employee)  
**Access Level:** View own appointments, manage own schedule, request time-off

---

## Table of Contents
1. [Employee Role Overview](#employee-role-overview)
2. [Initial Login](#initial-login)
3. [Dashboard Access](#dashboard-access)
4. [My Appointments](#my-appointments)
5. [My Schedule](#my-schedule)
6. [Time-Off Requests](#time-off-requests)
7. [Frontend Booking Form Testing](#frontend-booking-form-testing)
8. [Employee Limitations](#employee-limitations)

---

## Employee Role Overview

### Employee Capabilities
As an Employee, you have the following permissions:
- ✅ View your own appointments
- ✅ View your own schedule
- ✅ Cancel your own appointments (with restrictions)
- ✅ Reschedule your own appointments (with restrictions)
- ✅ Request time-off
- ✅ View time-off request status
- ✅ Update appointment notes

### Employee Restrictions
- ❌ Cannot view other employees' appointments
- ❌ Cannot create bookings for customers
- ❌ Cannot manage services
- ❌ Cannot manage other employees
- ❌ Cannot set own availability (managed by admin/manager)
- ❌ Cannot access settings
- ❌ Cannot view reports
- ❌ Cannot manage holidays
- ❌ Cannot manage add-ons or packages
- ❌ Cannot approve/reject time-off requests

---

## Initial Login

### Test: Employee Login
1. Log in to WordPress with employee credentials
   - **Username:** (provided by admin)
   - **Password:** (provided by admin)
2. Navigate to **RoloFlow** in the left sidebar
3. **Expected Result:** Limited menu displays with only:
   - Dashboard (My Appointments)
   - My Schedule
   - Time-Off Requests

4. **Expected Result:** These menu items should NOT be visible:
   - Bookings (full list)
   - Services
   - Employees
   - Schedule (all employees)
   - Holidays
   - Add-ons
   - Packages
   - Custom Fields
   - Reports
   - Email Templates
   - Settings

### Test: Verify Employee Permissions
1. Try to access bookings page directly via URL:
   ```
   /wp-admin/admin.php?page=roloflow-bookings
   ```
2. **Expected Result:** Access denied or redirected to own dashboard

---

## Dashboard Access

### Test: View Employee Dashboard
1. Navigate to **RoloFlow → Dashboard** (or "My Appointments")
2. **Expected Result:** Dashboard displays:
   - **Today's Appointments** - Your appointments for today
   - **Upcoming Appointments** - Your appointments for next 7 days
   - **This Week's Summary:**
     - Total appointments this week
     - Total hours scheduled
     - Completed appointments
   - **Calendar View** - Monthly calendar showing your booked dates
   - **Quick Stats:**
     - Appointments today
     - Appointments this week
     - Appointments this month

### Test: View Today's Appointments
1. Check **Today's Appointments** section
2. **Expected Result:** Each appointment shows:
   - Time
   - Customer name
   - Service/package name
   - Duration
   - Status
   - Quick actions (View Details, Add Notes)

### Test: View Upcoming Appointments
1. Check **Upcoming Appointments** section
2. **Expected Result:** List shows next 7 days of appointments
3. Verify appointments are sorted by date and time
4. Verify only YOUR appointments are visible (not other employees)

### Test: Calendar View
1. View the monthly calendar on dashboard
2. **Expected Result:**
   - Current month displayed
   - Dates with your appointments are highlighted
   - Click on a highlighted date shows appointments for that day
   - Can navigate to previous/next month
   - Only shows your appointments, not other employees'

---

## My Appointments

### Test: View Appointment Details
1. Click **View Details** on any appointment
2. **Expected Result:** Modal displays:
   - **Customer Information:**
     - Name
     - Email
     - Phone
     - Address
   - **Service Details:**
     - Service or package name
     - Duration
     - Price
   - **Appointment Details:**
     - Date
     - Time
     - Status
   - **Add-ons:** (if any)
   - **Customer Notes:** Special requests or notes
   - **Your Notes:** Notes you've added about this appointment

### Test: Add Notes to Appointment
1. Click **View Details** on an appointment
2. Scroll to **Your Notes** section
3. Enter notes: "Customer prefers window seat"
4. Click **Save Notes**
5. **Expected Result:**
   - Notes saved successfully
   - Notes visible when viewing appointment again
   - Notes are private (only you and managers/admins can see)

### Test: Update Appointment Notes
1. Open an appointment with existing notes
2. Edit the notes
3. Click **Save Notes**
4. **Expected Result:** Notes updated successfully

### Test: Filter Appointments by Status
1. Use status filter dropdown
2. Select **Confirmed**
3. **Expected Result:** Only your confirmed appointments display
4. Test other filters:
   - Pending
   - Completed
   - Cancelled

### Test: Filter Appointments by Date Range
1. Select **Start Date** (e.g., first day of month)
2. Select **End Date** (e.g., last day of month)
3. Click **Apply Filter**
4. **Expected Result:** Only your appointments within date range display

### Test: Search Your Appointments
1. Use search box to search by:
   - Customer name
   - Service name
   - Booking number
2. **Expected Result:** Matching appointments from your list display

### Test: View Past Appointments
1. Click **Past Appointments** tab or filter
2. **Expected Result:**
   - Shows all your completed appointments
   - Shows cancelled appointments
   - Sorted by date (most recent first)

---

## My Schedule

### Test: View Your Schedule
1. Navigate to **RoloFlow → My Schedule**
2. **Expected Result:** Page displays:
   - **Weekly Schedule** - Your work hours for each day
   - **Upcoming Appointments** - Calendar view of booked appointments
   - **Available Time Slots** - When you're available but not booked
   - **Approved Time-Off** - Dates you have off

### Test: View Weekly Schedule
1. Check the weekly schedule table
2. **Expected Result:** Table shows:
   - Each day of the week
   - Your work hours for each day (e.g., Monday 9:00 AM - 5:00 PM)
   - Days off are clearly marked
   - Cannot edit schedule (read-only for employees)

### Test: View Appointment Calendar
1. View the calendar on My Schedule page
2. **Expected Result:**
   - Current month displayed
   - Booked appointments shown on calendar
   - Available time slots indicated
   - Time-off dates marked differently
   - Can navigate between months

### Test: Check Availability for Specific Date
1. Click on a future date in the calendar
2. **Expected Result:** Modal or panel shows:
   - Your work hours for that day
   - Booked appointments with times
   - Available time slots
   - Any time-off on that date

### Test: View Next Week's Schedule
1. Click **Next Week** button or navigate calendar forward
2. **Expected Result:**
   - Shows your schedule for next week
   - Shows booked appointments
   - Shows available slots

---

## Time-Off Requests

### Test: View Time-Off Requests Page
1. Navigate to **RoloFlow → Time-Off Requests**
2. **Expected Result:** Page displays:
   - **Request Time-Off** button
   - **My Time-Off Requests** table with:
     - Start date
     - End date
     - Reason
     - Status (Pending, Approved, Rejected)
     - Submitted date
     - Actions (View, Cancel if pending)

### Test: Submit Time-Off Request (Single Day)
1. Click **Request Time-Off** button
2. Fill in request form:
   - **Start Date:** (select future date, e.g., 2 weeks from now)
   - **End Date:** (same as start date for single day)
   - **Reason:** "Personal appointment"
3. Click **Submit Request**
4. **Expected Result:**
   - Request submitted successfully
   - Status shows as "Pending"
   - Request appears in your time-off requests table
   - Notification sent to manager/admin

### Test: Submit Time-Off Request (Multiple Days)
1. Click **Request Time-Off** button
2. Fill in request form:
   - **Start Date:** (select future date)
   - **End Date:** (select date 3 days after start date)
   - **Reason:** "Vacation"
3. Click **Submit Request**
4. **Expected Result:**
   - Request submitted for date range
   - All dates in range marked as requested time-off
   - Status shows as "Pending"

### Test: View Time-Off Request Status
1. Check your time-off requests table
2. **Expected Result:** Each request shows:
   - Dates requested
   - Reason
   - Current status:
     - **Pending** (yellow badge) - Awaiting approval
     - **Approved** (green badge) - Approved by manager
     - **Rejected** (red badge) - Rejected by manager

### Test: Cancel Pending Time-Off Request
1. Find a pending time-off request
2. Click **Cancel** button
3. Confirm cancellation
4. **Expected Result:**
   - Request cancelled
   - Removed from pending requests
   - Dates become available again

### Test: View Approved Time-Off
1. Check for approved time-off requests
2. Navigate to **My Schedule**
3. **Expected Result:**
   - Approved time-off dates are marked on calendar
   - You're not available for bookings on these dates
   - Shows in "Approved Time-Off" section

### Test: View Rejected Time-Off
1. Check for rejected time-off requests
2. **Expected Result:**
   - Status shows as "Rejected"
   - Can see rejection reason (if provided by manager)
   - Can submit a new request for different dates

### Test: Time-Off Request Validation
1. Try to submit time-off request for past date
2. **Expected Result:** Error message "Cannot request time-off for past dates"
3. Try to submit request with end date before start date
4. **Expected Result:** Error message "End date must be after start date"
5. Try to submit request without reason
6. **Expected Result:** Warning or error "Please provide a reason"

### Test: Conflict Detection
1. Try to request time-off for dates with existing bookings
2. **Expected Result:**
   - Warning message displays
   - "You have existing appointments on these dates"
   - Option to proceed (manager will need to reschedule) or cancel request

---

## Frontend Booking Form Testing

### Test: View Booking Form as Customer
1. Log out of WordPress admin
2. Navigate to a page with booking form shortcode
3. **Expected Result:** Booking form displays normally

### Test: Verify You Appear as Available Employee
1. In booking form, select a service you're assigned to
2. Proceed to employee selection
3. **Expected Result:**
   - Your name appears in employee list
   - Your availability is accurate
   - Customers can select you

### Test: Verify Your Schedule Accuracy
1. As employee, note your work hours (e.g., Monday 9 AM - 5 PM)
2. In booking form, select yourself as employee
3. Select Monday as date
4. **Expected Result:**
   - Time slots shown match your work hours (9 AM - 5 PM)
   - No slots outside your work hours
   - Booked slots are not available

### Test: Verify Booking Appears in Your Dashboard
1. Complete a test booking selecting yourself as employee
2. Log back in as employee
3. Navigate to your dashboard
4. **Expected Result:**
   - New booking appears in your appointments
   - Shows in "Upcoming Appointments"
   - Shows on your calendar

### Test: Verify Time-Off Blocks Availability
1. As employee, submit and get approved time-off for tomorrow
2. Log out and view booking form
3. Try to book appointment with you for tomorrow
4. **Expected Result:**
   - Tomorrow is not available or shows no time slots
   - Cannot book you on time-off dates

### Test: Verify Accurate Service Assignments
1. Note which services you're assigned to (e.g., Haircut, Styling)
2. In booking form, select a service you're NOT assigned to
3. **Expected Result:**
   - Your name does not appear in employee selection
   - Only employees assigned to that service appear

---

## Employee Limitations

### Test: Cannot View Other Employees' Appointments
1. Try to access full bookings page
2. **Expected Result:**
   - Menu item not visible
   - Direct URL access denied
   - Can only see your own appointments

### Test: Cannot Create Bookings for Customers
1. Look for "Create Booking" or "Add Booking" button
2. **Expected Result:**
   - Button not visible
   - Cannot create manual bookings
   - Only managers/admins can create bookings

### Test: Cannot Manage Services
1. Try to navigate to Services page
2. **Expected Result:**
   - Menu item not visible
   - Cannot access services management
   - Cannot create, edit, or delete services

### Test: Cannot Set Own Availability
1. Navigate to **My Schedule**
2. Look for options to edit your work hours
3. **Expected Result:**
   - Schedule is read-only
   - Cannot change work hours
   - Cannot add/remove availability
   - Only managers/admins can set your schedule

### Test: Cannot Access Reports
1. Try to navigate to Reports page
2. **Expected Result:**
   - Menu item not visible
   - Cannot access reports
   - Cannot view revenue or analytics

### Test: Cannot Access Settings
1. Try to navigate to Settings page
2. **Expected Result:**
   - Menu item not visible
   - Cannot access plugin settings
   - Cannot configure payment gateways

### Test: Cannot Manage Holidays
1. Try to navigate to Holidays page
2. **Expected Result:**
   - Menu item not visible
   - Cannot create or edit holidays
   - Can only see holidays reflected in calendar

### Test: Cannot Approve Time-Off Requests
1. Navigate to Time-Off Requests
2. **Expected Result:**
   - Can only see your own requests
   - Cannot see other employees' requests
   - Cannot approve or reject requests
   - Can only submit and cancel your own requests

### Test: Cannot Cancel Other Employees' Appointments
1. Try to access bookings that aren't yours
2. **Expected Result:**
   - Cannot view other employees' bookings
   - Cannot cancel appointments you're not assigned to

---

## Employee Testing Checklist

### Dashboard
- [ ] View employee dashboard
- [ ] View today's appointments
- [ ] View upcoming appointments
- [ ] View calendar with your appointments
- [ ] Verify only your appointments visible

### My Appointments
- [ ] View appointment details
- [ ] Add notes to appointment
- [ ] Update appointment notes
- [ ] Filter appointments by status
- [ ] Filter appointments by date range
- [ ] Search your appointments
- [ ] View past appointments

### My Schedule
- [ ] View your weekly schedule
- [ ] View appointment calendar
- [ ] Check availability for specific date
- [ ] View next week's schedule
- [ ] Verify schedule is read-only

### Time-Off Requests
- [ ] Submit single-day time-off request
- [ ] Submit multi-day time-off request
- [ ] View time-off request status
- [ ] Cancel pending time-off request
- [ ] View approved time-off
- [ ] View rejected time-off
- [ ] Test time-off validation
- [ ] Test conflict detection

### Frontend Testing
- [ ] View booking form as customer
- [ ] Verify you appear as available employee
- [ ] Verify your schedule accuracy
- [ ] Verify booking appears in dashboard
- [ ] Verify time-off blocks availability
- [ ] Verify accurate service assignments

### Limitations Testing
- [ ] Cannot view other employees' appointments
- [ ] Cannot create bookings for customers
- [ ] Cannot manage services
- [ ] Cannot set own availability
- [ ] Cannot access reports
- [ ] Cannot access settings
- [ ] Cannot manage holidays
- [ ] Cannot approve time-off requests
- [ ] Cannot cancel other employees' appointments

---

## Common Employee Tasks

### Daily Tasks
1. **Check Today's Appointments**
   - Log in to WordPress admin
   - Navigate to RoloFlow Dashboard
   - Review today's appointments
   - Note any special customer requests

2. **Add Notes to Appointments**
   - After each appointment, add notes
   - Document any important details
   - Record customer preferences

3. **Check Tomorrow's Schedule**
   - Review upcoming appointments
   - Prepare for next day's services

### Weekly Tasks
1. **Review Week's Schedule**
   - Check upcoming week's appointments
   - Note any busy days
   - Plan accordingly

2. **Submit Time-Off Requests**
   - Request time-off at least 2 weeks in advance
   - Provide clear reason
   - Check approval status

### Monthly Tasks
1. **Review Past Month's Appointments**
   - Check completed appointments
   - Review any patterns
   - Note regular customers

2. **Plan Upcoming Time-Off**
   - Submit vacation requests
   - Plan personal days
   - Coordinate with team

---

## Tips for Employees

### Best Practices
1. **Check Dashboard Daily**
   - Review appointments each morning
   - Stay updated on schedule changes
   - Note any cancellations or reschedules

2. **Add Detailed Notes**
   - Document customer preferences
   - Note any issues or concerns
   - Record special requests for future reference

3. **Request Time-Off Early**
   - Submit requests at least 2 weeks in advance
   - Provide clear reasons
   - Check for conflicts with busy periods

4. **Keep Schedule Updated**
   - Inform manager of any availability changes
   - Report scheduling conflicts immediately
   - Communicate time-off needs promptly

5. **Professional Communication**
   - Respond to appointment notifications
   - Be punctual for scheduled appointments
   - Maintain professional notes

### Troubleshooting

**Issue: Can't see today's appointments**
- **Solution:** Refresh the page, verify you're logged in with correct account

**Issue: Time-off request not showing**
- **Solution:** Check if request was submitted successfully, contact manager if issue persists

**Issue: Appointment details not loading**
- **Solution:** Clear browser cache, try different browser, contact admin if problem continues

**Issue: Cannot add notes to appointment**
- **Solution:** Verify appointment is assigned to you, check if appointment is in the past

---

## Employee Notifications

### Email Notifications You Receive
1. **New Booking Assigned**
   - Sent when customer books appointment with you
   - Includes booking details
   - Includes customer information

2. **Booking Cancelled**
   - Sent when customer cancels appointment
   - Includes cancellation reason
   - Updates your schedule

3. **Booking Rescheduled**
   - Sent when appointment is rescheduled
   - Shows old and new date/time
   - Updates your calendar

4. **Time-Off Request Approved**
   - Sent when manager approves your request
   - Confirms dates approved
   - Updates your availability

5. **Time-Off Request Rejected**
   - Sent when manager rejects your request
   - May include rejection reason
   - Allows you to submit new request

### Notification Settings
- Check your WordPress profile for email notification preferences
- Ensure email address is correct
- Contact admin if not receiving notifications

---

## Mobile Access

### Test: Access Dashboard on Mobile
1. Open WordPress admin on mobile device
2. Log in with employee credentials
3. Navigate to RoloFlow Dashboard
4. **Expected Result:**
   - Dashboard is mobile-responsive
   - Appointments display clearly
   - Can view details on mobile
   - Calendar is touch-friendly

### Test: View Appointments on Mobile
1. Navigate to My Appointments on mobile
2. **Expected Result:**
   - List is readable on small screen
   - Can tap to view details
   - Filters work on mobile
   - Search is accessible

### Test: Submit Time-Off Request on Mobile
1. Navigate to Time-Off Requests on mobile
2. Submit a new request
3. **Expected Result:**
   - Form is mobile-friendly
   - Date pickers work on mobile
   - Can submit successfully
   - Confirmation displays properly

---

**Employee Testing Complete!** All employee-level features have been thoroughly tested.

## Quick Reference

### Your Permissions
✅ View own appointments  
✅ Add notes to appointments  
✅ View own schedule  
✅ Request time-off  
✅ View time-off status  

### What You Cannot Do
❌ View other employees' appointments  
❌ Create customer bookings  
❌ Manage services  
❌ Set own availability  
❌ Access reports  
❌ Change settings  
❌ Manage holidays  
❌ Approve time-off  

### Need Help?
Contact your manager or administrator for:
- Schedule changes
- Service assignments
- Technical issues
- Permission questions
- Training needs
