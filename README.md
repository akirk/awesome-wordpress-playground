# Awesome WordPress Playground [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[WordPress Playground](https://wordpress.org/playground/) is [WordPress](https://wordpress.org/) in one click. It's a platform that lets you run WordPress instantly on any device without a host. It’s your place to build, experiment, test, and grow.

Explore applications built with WordPress Playground and tools for building your own.

## Contents

- [Official Links](#official-links)
- [Applications](#applications)
- [Building Blueprints](#building-blueprints)
- [Tools](#tools)
- [Tutorials & Guides](#tutorials--guides)
- [Contribute](#contribute)

## Official Links

- [WordPress Playground](https://playground.wordpress.net/) - Run WordPress in your browser. Edit Blueprints, use the terminal, inspect test emails, and debug PHP with Xdebug.
- [WordPress.org/Playground](https://wordpress.org/playground/) - WordPress Playground explained on WordPress.org.
- [Playground Team Blog](https://make.wordpress.org/playground/) - Follow new features, releases, and calls for testing.
- [WordPress Playground on GitHub](https://github.com/WordPress/wordpress-playground) - The source code for the playground.
- [WordPress Blueprints on GitHub](https://github.com/WordPress/blueprints) - Explore the source files behind the Blueprints Gallery and contribute your own Blueprints.
- [Playground Tools on GitHub](https://github.com/WordPress/playground-tools) - Tools and applications built using WordPress Playground.

## Applications

- [ClientBrief WP](https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/IberiaTools/clientbrief-wp/main/playground/blueprint.json) - Launch a pre-seeded WordPress admin sandbox for testing no-login magic-link client content portals and strict Draft imports in the browser.
- [My WordPress](https://my.wordpress.net/) - A version of Playground that saves your site in your browser. Since the site runs only locally, it’s unreachable from the public web. That makes it a good fit for personal tools like the trip planner and cookbook in [WP Apps](https://wpapps.kirk.at/apps/).
- [PHP Playground](https://playground.wordpress.net/php-playground.html) - Write and run PHP snippets in your browser.
- [Playground inside Playground](https://playground.wordpress.net/#{%22landingPage%22:%22/wp-admin/post.php?post=1&action=edit%22,%22steps%22:[{%22step%22:%22login%22},{%22step%22:%22installPlugin%22,%22pluginData%22:{%22resource%22:%22wordpress.org/plugins%22,%22slug%22:%22interactive-code-block%22}},{%22step%22:%22writeFile%22,%22path%22:%22/wordpress/post.txt%22,%22data%22:%22%3C!--%20wp:wordpress-playground/playground%20{%5C%22codeEditor%5C%22:true,%5C%22files%5C%22:[{%5C%22name%5C%22:%5C%22index.php%5C%22,%5C%22contents%5C%22:%5C%22%3C?php%5C%5C%5C%5Cn/**%5C%5C%5C%5Cn%20*%20Plugin%20Name:%20A%20WordPress%20plugin%5C%5C%5C%5Cn%20*/%5C%5C%5C%5Cnadd_action('init',%20function()%20{%5C%5C%5C%5Cn%20%20update_option('blogname',%20'This%20is%20a%20Playground%20demo!');%5C%5C%5C%5Cn});%5C%22}]}%20/--%3E%22},{%22step%22:%22runPHP%22,%22code%22:%22%3C?php%20require%20'/wordpress/wp-load.php';%20kses_remove_filters();%20wp_update_post(['ID'=%3E1,'post_title'%20=%3E%20'Playground%20Plugin%20Editor',%20'post_content'=%3Efile_get_contents('/wordpress/post.txt')]);%22}]}) - Edit a sample plugin in the WordPress Playground Block and preview the result.
- [Playground Synchronization](https://playground.wordpress.net/demos/sync.html) - Make changes in either of two Playgrounds and watch them appear in the other.
- Pull Request Previews - On [WordPress Core](https://github.com/WordPress/wordpress-develop/pulls) or [Gutenberg](https://github.com/WordPress/gutenberg/pulls) pull requests, follow the Playground link in the bot’s comment to test the changes in your browser.
- [Time Traveling](https://playground.wordpress.net/demos/time-traveling.html) - Record changes to a site, then choose which ones to replay.
- [Translate Live](https://translate.wordpress.org/projects/wp-plugins/friends/dev/de/default/playground/) - Translate plugins and themes in context. This example opens the German translation of [Friends](https://wordpress.org/plugins/friends/).
- [WordPress Block Development Examples](https://wordpress.github.io/block-development-examples) - Learn block development through code examples and live demos.
- [WordPress Code Reference](https://developer.wordpress.org/reference/classes/wp_html_processor/class_list/) - Run PHP examples in the documentation. Try listing the CSS classes on an HTML element.
- [WordPress Museum](https://janjakes.github.io/wordpress-museum/) - Tour WordPress release history in a 3D museum and try older versions in Playground.
- [WP-CLI in the browser](https://playground.wordpress.net/demos/wp-cli.html) - Run WP-CLI commands and see the results in Playground.

## Building Blueprints

- [Blueprint Builder](https://playground.wordpress.net/builder/builder.html) - Write Blueprints with autocomplete and preview them in Playground.
- [Blueprints Gallery](https://wordpress.github.io/blueprints/gallery.html) - Browse starter sites, apps, and developer examples. Launch a demo or inspect its Blueprint.
- [Community Plugin Library](https://wordpress.github.io/blueprints/plugins.html?filter=all) - Try interactive plugin demos from plugin authors and community contributors.
- [Playground Builder](https://akirk.github.io/playground-builder/) - Choose plugins, a theme, WordPress and PHP versions, and a language to build a Blueprint. You can also [install Playground Builder on your own WordPress site](https://wpapps.kirk.at/apps/playground-builder/).
- [Pootle Playground](https://pootleplayground.com/) - Configure a Blueprint, share a link to the Playground, and track how many times it’s viewed.
- [Playground Step Library](https://akirk.github.io/playground-step-library/) - Drag and drop custom steps to build a Blueprint, or import a Blueprint file or Playground URL to edit its steps.

## Tools

- [Edit Visually Browser Extension](https://github.com/WordPress/playground-tools/tree/trunk/packages/edit-visually-browser-extension) - Edit GitHub issue descriptions and other text formats using WordPress blocks in Playground.
- [Museum of Block Art](https://block-museum.com/) - Explore interactive demos of WordPress blocks.
- [Playground Agent Skill](https://developer.wordpress.org/playground/guides/agent-skill-wp-playground/) - Teach coding agents to write Blueprints and run WordPress in the browser or from the command line.
- [Playground CLI](https://developer.wordpress.org/playground/developers/local-development/wp-playground-cli/) - Start a local WordPress site, mount a plugin or theme, or run a Blueprint. Replaces wp-now.
- [Playground MCP Server](https://github.com/WordPress/wordpress-playground/tree/trunk/packages/playground/mcp) - Connect an AI assistant to a running Playground to inspect pages and test changes.
- [Playground PR Preview GitHub Action](https://wordpress.github.io/action-wp-playground-pr-preview/) - Add a button to plugin and theme pull requests so reviewers can try changes in Playground.
- [Reprint](https://wordpress.org/plugins/reprint/) - Clone a WordPress site into Playground to test changes on a copy.
- [WordPress Contributor Toolkit](https://wordpress.github.io/contributor-toolkit/) - Set up a local WordPress Core or Gutenberg development environment with a desktop app powered by Playground.
- [WordPress Playground Block](https://wordpress.org/plugins/interactive-code-block/) - Embed a Playground in a post or page.
- [WordPress Playground for VS Code](https://marketplace.visualstudio.com/items?itemName=WordPressPlayground.wordpress-playground) - Run a WordPress development server without any dependencies.
- [wp-env](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/#wordpress-playground-runtime) - Run a local WordPress development environment without Docker using `wp-env start --runtime=playground`.

## Tutorials & Guides

- [WordPress Playground Documentation](https://developer.wordpress.org/playground/) - An introduction to WordPress Playground.
- [WordPress Playground README](https://github.com/WordPress/wordpress-playground#readme) - An explanation of WordPress Playground and how to get started.
- [Blueprints 101](https://developer.wordpress.org/playground/blueprints/tutorial/) - Learn how to run a Blueprint and build your first one.
- [PHP Code Snippets](https://developer.wordpress.org/playground/guides/php-code-snippets/) - Embed editable PHP examples on a web page so readers can run them in place.
- [Query API](https://developer.wordpress.org/playground/developers/apis/query-api/) - How to configure playground.wordpress.net via query parameters.
- [Blueprint Data Format](https://developer.wordpress.org/playground/blueprints/data-format/) - Configure a site with JSON properties such as `landingPage`, `preferredVersions`, and `steps`.
- [Playground on WordPress.tv](https://wordpress.tv/tag/wordpress-playground/) - Talks from WordCamps on WordPress Playground.

## Contribute

Contributions welcome! Read the [contribution guidelines](contributing.md) first.
