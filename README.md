# Journey Optimizer B2B API documentation

This repository contains the developer guides and OpenAPI reference for Adobe Journey Optimizer B2B Edition External Actions.

## Navigation

To update the table of contents, edit [src/pages/config.md](src/pages/config.md). Keep the top-level `pages` and `subPages` entries aligned, and arrange the guides in integration order.

This site uses Edge Delivery Services. Do not run `npm run buildNavigation`: it is a one-time Gatsby migration command that requires `gatsby-config.js` and overwrites the navigation configuration.

## Validation

Use the Node.js version required by [package.json](package.json).

To check the Markdown and its links, run:

```bash
npm run lint
npm run link:checkAllLinks
```

Also validate [the OpenAPI specification](static/ajo-b2b-external-actions.yaml) with an OpenAPI 3.0 validator. Check the service definition JSON examples and Postman request bodies against their corresponding schemas; Markdown lint alone does not validate these payloads.

## Publication

To preview changes before publishing, run the **Staging** workflow from your working branch. Branch names must not contain slashes. For the initial deployment or to replace references to a deleted branch, select **Force deploy all files**.

Before merging to `main`, verify the following on [staging](https://developer-stage.adobe.com/journey-optimizer-b2b-apis/):

- The table of contents includes every guide.
- The API reference renders without specification-loading errors.
- The Postman collection download works.

Merging to `main` triggers production deployment. After deployment, repeat these checks on the [production site](https://developer.adobe.com/journey-optimizer-b2b-apis/).

For platform instructions, see the [ADP Developer Site Documentation](https://developer-stage.adobe.com/dev-docs-reference/).
