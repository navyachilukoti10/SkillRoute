# Google Analytics 4 & Google Tag Manager Setup Guide

## STEP 1: Create Google Analytics 4 Property

1. Go to [Google Analytics](https://analytics.google.com/)
2. Click "Admin" (gear icon)
3. Click "Create Property"
4. Enter property name: **SkillRoute AI**
5. Select timezone and currency
6. Click "Next" and complete the setup
7. Copy your **Measurement ID** (format: G-XXXXXXXXXX)

## STEP 2: Create Google Tag Manager Container

1. Go to [Google Tag Manager](https://tagmanager.google.com/)
2. Click "Create Account" (if new) or "Create Container"
3. Container name: **SkillRoute AI**
4. Select "Web" as container type
5. Copy your **Container ID** (format: GTM-XXXXXXX)

## STEP 3: Update Tracking Codes ✅ COMPLETED

### Your tracking IDs are already configured:

1. **GTM Container ID**: `GTM-PMJT2WC5` ✅
2. **GA4 Measurement ID**: `G-HGRL9BVRC6` ✅
3. **GTM Noscript**: Updated ✅

## STEP 4: Create Custom Dimensions in GA4

Go to GA4 → Admin → Custom Definitions → Custom Dimensions

Create these **3 Custom Dimensions**:

1. **button_name**
   - Scope: Event
   - Description: Name of the button clicked

2. **form_name**
   - Scope: Event
   - Description: Name of the form submitted

3. **scroll_percentage**
   - Scope: Event
   - Description: Percentage of page scrolled (25, 50, 75, 100)

## STEP 5: Create Custom Metrics in GA4

Go to GA4 → Admin → Custom Definitions → Custom Metrics

Create these **2 Custom Metrics**:

1. **button_click_count**
   - Scope: Event
   - Type: Count
   - Description: Total number of button clicks

2. **form_submit_count**
   - Scope: Event
   - Type: Count
   - Description: Total number of form submissions

## STEP 6: Create Calculated Metric in GA4

Go to GA4 → Admin → Custom Definitions → Calculated Metrics

Create this **1 Calculated Metric**:

**Engagement Score**
- Formula: `(button_click_count + form_submit_count + file_download_count) / sessions`
- Description: Engagement score based on user interactions

## STEP 7: Configure GTM Tags

### In Google Tag Manager, create these tags:

1. **GA4 Configuration Tag**
   - Tag Type: Google Analytics: GA4 Configuration
   - Measurement ID: Your GA4 Measurement ID
   - Trigger: All Pages

2. **GA4 Event Tag - Button Clicks**
   - Tag Type: Google Analytics: GA4 Event
   - Configuration Tag: Select your GA4 Configuration tag
   - Event Name: `button_click`
   - Parameters:
     - `button_name`: {{Button Name}}
     - `page_location`: {{Page URL}}
     - `page_title`: {{Page Title}}
   - Trigger: Custom Event - `button_click`

3. **GA4 Event Tag - Form Submissions**
   - Tag Type: Google Analytics: GA4 Event
   - Event Name: `form_submit`
   - Parameters:
     - `form_name`: {{Form Name}}
     - `page_location`: {{Page URL}}
     - `page_title`: {{Page Title}}
   - Trigger: Custom Event - `form_submit`

4. **GA4 Event Tag - Scroll Depth**
   - Tag Type: Google Analytics: GA4 Event
   - Event Name: `scroll_depth`
   - Parameters:
     - `scroll_percentage`: {{Scroll Percentage}}
     - `page_location`: {{Page URL}}
     - `page_title`: {{Page Title}}
   - Trigger: Custom Event - `scroll_depth`

5. **GA4 Event Tag - File Downloads**
   - Tag Type: Google Analytics: GA4 Event
   - Event Name: `file_download`
   - Parameters:
     - `file_name`: {{File Name}}
     - `file_extension`: {{File Extension}}
     - `link_url`: {{Click URL}}
   - Trigger: Custom Event - `file_download`

6. **GA4 Event Tag - Outbound Clicks**
   - Tag Type: Google Analytics: GA4 Event
   - Event Name: `outbound_click`
   - Parameters:
     - `link_url`: {{Click URL}}
     - `link_text`: {{Click Text}}
   - Trigger: Custom Event - `outbound_click`

7. **GA4 Event Tag - Video Events**
   - Tag Type: Google Analytics: GA4 Event
   - Event Name: `video_start`, `video_progress`, `video_complete`
   - Parameters:
     - `video_title`: {{Video Title}}
     - `video_url`: {{Video URL}}
   - Trigger: Custom Event - `video_start`, `video_progress`, `video_complete`

## STEP 8: Testing Your Implementation

### Test using GTM Preview Mode:
1. Click "Preview" in GTM
2. Enter your website URL
3. Interact with buttons, forms, scroll, etc.
4. Verify events are firing in the GTM debugger

### Test using GA4 DebugView:
1. Install [Google Analytics Debugger](https://chrome.google.com/webstore/detail/google-analytics-debugger/jnkmfdileelhofjcijamephohjechhna) Chrome extension
2. Enable it
3. Go to GA4 → Admin → DebugView
4. Interact with your website
5. Verify events appear in real-time

### Test using Browser Network Tab:
1. Open Chrome DevTools → Network tab
2. Filter by "collect" or "gtm"
3. Interact with your website
4. Verify requests are being sent

### Test using GA4 Realtime Reports:
1. Go to GA4 → Reports → Realtime
2. Interact with your website
3. Verify events appear in real-time

## Events Being Tracked

The following events are automatically tracked:

1. **page_view** - When page loads
2. **button_click** - Hero CTA, Footer CTA, Form Submit button
3. **form_submit** - Skill assessment form submission
4. **scroll_depth** - At 25%, 50%, 75%, 100% scroll
5. **file_download** - PDF download
6. **outbound_click** - LinkedIn, Coursera, Job Portals links
7. **video_start** - When video starts playing
8. **video_progress** - At 25%, 50%, 75%, 100% of video
9. **video_complete** - When video ends

## Auto-Collected GA4 Events

These events are automatically collected by GA4:
- `scroll`
- `file_download`
- `outbound_click`
- `video_start`, `video_progress`, `video_complete`
- `user_engagement`

## Next Steps

1. Replace the placeholder IDs in `index.html`
2. Create the custom dimensions and metrics in GA4
3. Set up the GTM tags as described
4. Test using all methods mentioned
5. Publish your GTM container
6. Verify data is flowing in GA4 Realtime reports

