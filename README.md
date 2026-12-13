# jebfarneth.com

A dark, single-page academic site about financial software and legal research, with a full-screen graduation portrait and floating navigation. The page includes About, Projects, Research, Technical notes, Education, and Contact.

`index.html` contains the HTML, CSS, and a small script for section reveals and the current navigation state. Content and links also work without JavaScript; reduced-motion preferences disable animated reveals and smooth scrolling. There is no build step. The site uses Inter for body text and Newsreader for the name, with system font fallbacks, and is hosted on AWS S3 + CloudFront. Existing `/alpha` and `/enron` pages are separate and remain in place.

`graduation.jpg` is the original Cortland graduation photo, framed in CSS for the opening image and a muted contact background.

## Local preview

From this repository:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>.

The résumé link is commented out in `index.html` until `resume.pdf` is replaced with an updated version.

## Publishing

Review the local preview before approving a merge to `main` or deployment. Upload only changed site files; do not use `~/projects/deploy.sh`, which syncs a stale copy.

After approval and merge, upload the new portrait and HTML, then invalidate the page's CloudFront paths:

```sh
aws s3 cp graduation.jpg s3://jebfarneth.com/graduation.jpg --content-type "image/jpeg"
aws s3 cp index.html s3://jebfarneth.com/index.html --content-type "text/html; charset=utf-8"
aws cloudfront create-invalidation --distribution-id E2AX9C01Z5V8OD --paths "/index.html" "/"
```

## Author

Jeb Farneth · [GitHub](https://github.com/jebfarneth)
