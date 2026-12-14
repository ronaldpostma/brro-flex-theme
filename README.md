# Brro Flex Theme

The Brro Flex Theme is a minimalistic WordPress theme designed to be a flexible starting point for custom projects. It is intended to be copied and customized per project, allowing developers to add site-specific templates and styles as needed.

## Purpose

The primary purpose of the Brro Flex Theme is to provide a clean and efficient foundation for WordPress development. It includes a set of utility classes based on CSS Flexbox, enabling developers to quickly implement responsive layouts without the need for extensive custom CSS.

## Features

- **Flexbox Utility Classes**: A comprehensive set of utility classes to facilitate the creation of flexible and responsive layouts.
- **Minimalistic Design**: A barebones design that serves as a blank canvas for custom styling and templates.
- **Project-Specific Customization**: Designed to be duplicated and tailored for individual projects, allowing for unique site-specific templates and features.

## Getting Started

1. **Copy the Theme**: Duplicate the Brro Flex Theme into your WordPress themes directory.
2. **Customize**: Add your site-specific templates and styles.
3. **Activate**: Activate the theme in the WordPress admin panel.

## Flexbox Utility Classes

The theme includes `assets/css/utilities.css` with flex, alignment, visibility and responsive `tab:` / `mob:` classes to help you implement responsive designs quickly.

## Sliders

The starter ships Swiper (CDN + shared init in `inc/swiper-init.php`). Each site picks one slider: Swiper, or the brro-fx slider from the Brro FX plugin (1.4.0+). When a site uses the brro-fx slider, remove the Swiper enqueue, `inc/swiper-init.php` and the Swiper CSS block.


## License

This theme is licensed under [GPLv2 or later](https://github.com/ronaldpostma/brro-flex-theme/blob/main/LICENSE).
