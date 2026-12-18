| Task | File or command |
| --- | --- |
| Install locally with Ruby and Bundler | Run `bundle config set --local path vendor/bundle` once, then `bundle install` |
| Preview the site | Run `bundle exec jekyll serve --drafts` and open http://localhost:4000 |
| Check the build | `bundle exec jekyll build` |
| Edit the biography | `index.html` |
| Update contact details or site settings | `_config.yml` (restart Jekyll after editing) |
| Change navigation or homepage cards | `_data/navigation.yml` (a description adds a card) |
| Replace the photo, résumé or public key | `assets/profile.jpg`, `assets/resume.pdf`, `assets/age1pq1.txt` |
| Add a project | `_data/projects.yml` |
| Add a publication | `_data/publications.yml` (conference opening date and DOI link) |
| Start a draft | Copy `_drafts/example.md` and set the title and topic |
| Publish a post | Move the draft to `_posts/YYYY-MM-DD-title.md` |
| Change a post’s tag | Edit its `topic` field (defaults to General) |
| Edit the disclaimer | `_layouts/post.html` |
| Edit the header or footer | `_layouts/default.html` |
| Adjust colors and layout | `assets/main.css` |

## License

Copyright © 2026 Samuel Woronick.

Unless otherwise indicated, all original materials in this
repository and on the associated website are licensed under
the [Limited AI Reciprocity License 1.0](LICENSE).

### Exclusions and Reserved Rights

Personal documents, photographs, and audiovisual media are excluded from this license. All rights reserved.

No rights to my name, likeness, voice, or other attributes of personal identity, including synthetic representations thereof, are granted under this license. All applicable rights of privacy and publicity are expressly reserved.

These reservations do not restrict uses otherwise permitted by applicable law.

Third-party materials remain subject to their respective licenses.

License identifier: LicenseRef-Limited-AI-Reciprocity-1.0
