# Automation 01 — Medical Clinic Patient Records & Test Results

## Business Problem

Medical clinics often manage patient appointments, blood tests, X-rays and medical reports using different systems.

Staff need to manually update patient records, check whether test results are available and notify patients. This process is time-consuming and can lead to delays and administrative errors.

The proposed automation will help the clinic organise medical records, track test results and notify patients when their results are ready.

## Trigger

A new medical test result is uploaded to the clinic's system.

Trigger type: Webhook.

## Steps

1. Receive a notification when a new test result is uploaded, such as a blood test or X-ray report.
2. Validate the patient ID, test type and result status.
3. Update the patient's record in the clinic's system.
4. Check whether the result has been reviewed and approved by an authorised healthcare professional.
5. Send the patient an email notification when the approved result is available.
6. Allow the patient to securely log in and view their results.

## Failure Questions

### What if it fires twice?

The system should check the unique test result ID to prevent duplicate records and notifications.

### What if a step fails halfway?

The system should log the error and allow the failed step to be retried without duplicating completed actions.

### What data crosses a third party, and is any of it personal?

The system processes sensitive personal information, including patient identifiers, medical test results and appointment information.

Only the minimum necessary information should be shared with third-party automation services.

Medical records must be protected through authentication, role-based access control, encryption and compliance with GDPR.

Email notifications should not include medical results or sensitive health information.

## Expected Outcome

A working automation that updates patient records and notifies patients when their approved test results are available.

The automation will reduce manual administrative work, improve communication and support secure access to medical information.
A working automation that updates patient records and notifies patients when their approved test results are available.

The automation will reduce manual administrative work, improve communication and support secure access to medical information.
