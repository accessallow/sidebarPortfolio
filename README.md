# Sidebar Portfolio (2015)

A personal portfolio and resume site with sidebar navigation, built with PHP and Bootstrap 3.

![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-3-7952B3?logo=bootstrap&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)

## Overview

My personal site from February 2015. A single `index.php` front controller renders a shared template and loads a content fragment based on the `?id=` query parameter, so the pages work like a lightweight PHP router. The Projects page lists the work I was doing at the time: Sanchaar College ERP, an ERP for an electronics departmental store, MyLog and Expenser.

## Pages

| URL | Content file |
|-----|--------------|
| `index.php?id=1` | `site_content/home.html` |
| `index.php?id=2` | `site_content/projects.html` |
| `index.php?id=3` | `site_content/resume.html` |
| `index.php?id=4` | `site_content/academics.html` |
| `index.php?id=5` | `site_content/about.html` |
| any other id | `site_content/oops.html` |

## Project Structure

```
index.php            front controller (id -> content fragment)
template/            header.php with sidebar navigation, footer.php
site_content/        page fragments
assets/              Bootstrap 3, styles, images, resume PDF
```

## Run locally

```bash
php -S localhost:8000
```

Then open http://localhost:8000.

> My current portfolio lives at [accessallow.github.io](https://accessallow.github.io).

## Author

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
