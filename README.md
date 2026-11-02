# jebfarneth.com

A minimal, single-page academic site focused on AI and e-discovery. The page includes About, Research, Publications, Projects, Education, and Contact.

`index.html` contains the HTML and CSS; there is no JavaScript or build step. The site uses Inter with system font fallbacks and is hosted on AWS S3 + CloudFront. Existing `/alpha` and `/enron` pages are separate and remain in place.

## Local preview

From this repository:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>.

The résumé link is commented out in `index.html` until `resume.pdf` is replaced with an updated version.

## Publishing

Review the local preview before approving a merge to `main` or deployment. Upload only changed site files; do not use `~/projects/deploy.sh`, which syncs a stale copy.

After approval and merge, deploy the HTML and invalidate its CloudFront paths:

```sh
aws s3 cp index.html s3://jebfarneth.com/index.html --content-type "text/html; charset=utf-8"
aws cloudfront create-invalidation --distribution-id E2AX9C01Z5V8OD --paths "/index.html" "/"
```

## Author

Jeb Farneth · [GitHub](https://github.com/jebfarneth)
