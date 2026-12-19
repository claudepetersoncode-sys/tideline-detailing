# Tideline Auto Detailing

Fictional New Haven mobile detailing business. The contact details are samples and the vehicle image is AI-generated.

## Edit the demo
1. Sign in at https://app.pagescms.org with GitHub and authorize this repository. Select main, then Business and packages. Alternatively, edit content.json directly in GitHub.
2. Update the brand, area, hours, contact details and packages. Keep at least one vehicle and package. Each price is the package base plus the vehicle surcharge in USD. Mark one package featured. Use default for the included image or paste an HTTPS image URL.
3. Save to main. Check the deployment under Actions, then refresh the website. Give clients their own editor access. Never put passwords in this repository.

Keep demo mode enabled for samples. For a client, copy these files into a separate repository. Replace the example information, update the fallback title and description in index.html and disable demo mode. Test the contact links. Quote requests open a draft in the customer's email app. The customer has to send the email. No server stores the request.

## Hosting
GitHub Pages serves main from the root. For Cloudflare Pages, import this repository, set main as production, use no framework, exit 0 as the build command and the repository root as output. No build tools or external scripts are required.

For local testing run python3 -m http.server 8000 in this folder and open http://localhost:8000.
