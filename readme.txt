=== Frontend Dashboard Custom Post and Taxonomies ===
Contributors: vinoth06, buffercode
Tags: frontend dashboard, custom post type, cpt, taxonomies, frontend submission
Donate link: https://www.paypal.com/paypalme2/buffercode
Requires at least: 6.5
Tested up to: 7.1
Requires PHP: 8.0
Stable tag: 3.0.8
Requires Plugins: frontend-dashboard
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add, manage, and customize custom post types and custom taxonomies directly inside Frontend Dashboard.

== Description ==

> #### Notice
> This is a free add-on plugin for [Frontend Dashboard](https://buffercode.com/plugin/frontend-dashboard). Please install and activate Frontend Dashboard (v3.0.0+) to use this plugin.

**Frontend Dashboard Custom Post and Taxonomies** enables seamless creation and frontend submission workflows for WordPress custom post types, categories, and tags.

### Key Features
* **Post Status Control**: Allow frontend users to submit posts directly to Published or Pending Review status based on user roles.
* **Custom Post Type Builder**: Create, edit, and configure custom post types with custom icons, menu order, and supported attributes.
* **Custom Taxonomy Builder**: Create custom hierarchical (categories) and non-hierarchical (tags) taxonomies attached to any post type.
* **Role-Based Access**: Restrict post submission, editing, and taxonomy assignments based on specific user roles.
* **Disable Default Attributes**: Selectively disable built-in post attributes (featured images, content editor, excerpt, comments) per post type.
* **Frontend Post Management**: Full frontend CRUD interface for users to add, edit, preview, and delete their own posts.

== Installation ==

1. Upload the `frontend-dashboard-custom-post` directory to the `/wp-content/plugins/` directory.
2. Activate the plugin through the 'Plugins' menu in WordPress.
3. Ensure **Frontend Dashboard** is installed and active.
4. Navigate to **Frontend Dashboard > Custom Post** or **Custom Taxonomies** to start configuring.
5. Save settings.

For more documentation and FAQs, visit [https://faq.frontenddashboard.com/addons-free/custom-post/overview/](https://faq.frontenddashboard.com/addons-free/custom-post/overview/).

== Changelog ==

= 3.0.8 =
* Feature: Post Form Placement Rendering: Updated frontend Add Post and Edit Post forms to render custom post fields in their configured placement slots: Above Content (between Title and Content), Below Content, and Sidebar Fields (right-hand sidebar).
* Feature: Taxonomy-Bound Field Sync: Integrated automatic term loading and `wp_set_object_terms()` synchronization on frontend post submission for Select, Radio, and Checkbox fields bound to WordPress taxonomies.
* Compatibility: Full compatibility with Frontend Dashboard Core v3.9.0.

= 3.0.7 =
* Feature: Multi-Author Editorial Oversight & Post Permissions: Added configurable role permissions under Dashboard Settings -> Post/Custom Post -> "Allow User Roles to View Other Authors' [Post Type]" allowing administrators to grant Editors, Reviewers, or custom roles visibility over peer articles on the frontend.
* Feature: Editorial Conflict & Duplicate Submission Avoidance: Editorial teams can monitor pipeline drafts, pending reviews, and scheduled articles submitted across all authors directly from the frontend dashboard.
* Security: Object-Level Authorization & IDOR Defense: Enforced capability and ownership checks (`edit_others_posts`, `delete_others_posts`) across frontend post save, edit, and deletion handlers.
* Enhancement: Action Button Contextual Visibility: Frontend post management tables dynamically adapt edit and delete action buttons based on object ownership and user capabilities.

= 3.0.6 =
* Feature: Featured Post Indicator: Added prominent visual "Featured" badge indicator in frontend post lists for posts highlighted as featured.
* Feature: Post Submission Redirect: Added `fed_redirect_url` support to frontend post creation and editing forms, seamlessly returning authors to the post list view after submitting a new post or requesting review.
* Enhancement: Context-Aware Form Action Buttons: Form submission buttons dynamically display intuitive localized text ("Submit for Review", "Publish", "Update") based on user post publishing permissions and current post status.
* Compatibility: Fully compatible with Frontend Dashboard Core v3.0.18 and Frontend Dashboard Pay Per Post v3.0.0.

= 3.0.5 =
* Feature: Added `fed_dashboard_post_form_before_submit` action hook in frontend post creation and editing templates (`menu/class-fed-cp-menu.php`), allowing monetization and add-on extensions to seamlessly render pricing notices, payment rules, featured add-on selectors, and prepaid package credits before form submission.
* Compatibility: Fully compatible with Frontend Dashboard Core v3.0.17 and Frontend Dashboard Pay Per Post v3.0.0.

= 3.0.4 =
* Fix: Resolved category and custom taxonomy selection not persisting when creating or editing posts via frontend post forms.
* Compatibility: Fully compatible with Frontend Dashboard Core v3.0.14 and WordPress 6.7.

= 3.0.3 =
* Fix: Prevented smart quote conversion and HTML attribute corruption when publishing or updating custom post content, preserving image tags and attributes across edit cycles.
* Compatibility: Fully compatible with Frontend Dashboard Core v3.0.9 and WordPress 6.7.

= 3.0.2 =
* Feature: Declared official WordPress 6.5+ plugin dependency on Frontend Dashboard core (Requires Plugins header).
* Compatibility: Updated minimum WordPress version requirement to 6.5+.

= 3.0.1 =
* Fix: WordPress.org plugin review and security compliance improvements.

= 3.0.0 =
* Major Release: Full compatibility and deep integration with Frontend Dashboard 3.0.0 App Shell.
* Modernized admin settings and field builders.
* Improved frontend submission forms, file attachment handling, and taxonomy selection.
* Enhanced role permissions, soft-delete capabilities, and post listing pagination.
* Security: Enhanced nonce verification and capability checks on all submission actions.
* Fully tested with WordPress 6.7 and PHP 8.0 / 8.1 / 8.2 / 8.3.

More Changelogs:
https://faq.frontenddashboard.com/changelog/custom-post/

== Upgrade Notice ==

= 3.0.7 =
Adds role-based visibility control ("Allow User Roles to View Other Authors' [Post Type]") for multi-author editorial teams, IDOR security protections, and contextual action buttons.

= 3.0.5 =
Adds `fed_dashboard_post_form_before_submit` action hook for monetization and add-on extensions. Fully compatible with Frontend Dashboard Core v3.0.17 and Frontend Dashboard Pay Per Post v3.0.0.

= 3.0.4 =
Fixes custom post category and taxonomy term assignment when saving posts from frontend forms.

= 3.0.3 =
Maintenance update: Fixes custom post content attribute sanitization and preserves image tags across edit cycles. Fully compatible with Frontend Dashboard Core 3.0.9.

= 3.0.2 =
Maintenance & dependency update: Declared official WordPress 6.5+ plugin dependency on Frontend Dashboard core.

= 3.0.1 =
Minor update: Security escaping and WordPress standards compliance fixes.

= 3.0.0 =
Major release: Modernized CPT/Taxonomy management and complete compatibility with Frontend Dashboard 3.0.0.

== Screenshots ==
1. Custom Post Type
2. Frontend Custom Post View
3. Settings - Custom post type
