# DAPUR IBU — Android starter project

## Kandungan versi asas
- Android WebView app with offline recipe data.
- BM/English toggle.
- Recipe search and category filters.
- Recipe detail, ingredients and cooking steps.
- Favorites stored locally.
- Grocery list stored locally; add recipe ingredients.
- Weekly menu suggestion.
- Adult BMI calculator with category and reference weight range.
- Balanced eating guide and sample 7-day healthy menu.
- AdMob banner integrated using Google's official test App ID and test banner unit ID.
- GitHub Actions workflow builds APK and AAB.

## Build from a phone using GitHub
1. Create a new GitHub repository named `Dapur-Ibu`.
2. Upload all files/folders from this ZIP into the repository (keep folder structure).
3. Open the repository > Actions.
4. Select `Build DAPUR IBU Android` > Run workflow.
5. When successful, open the run > Artifacts > download `Dapur-Ibu-Android`.
6. Extract the artifact to get the APK and AAB.

## Important before Google Play release
- The AdMob IDs in this project are Google's TEST IDs. Do not publish with test IDs. Create your own AdMob app and banner ad unit, then replace:
  - AndroidManifest.xml APPLICATION_ID
  - MainActivity.kt banner adUnitId
- The current Premium screen / Google Play Billing purchase flow is not yet connected. A real Premium subscription or one-time product needs a Play Console product ID and Billing integration.
- This starter contains 30 carefully prepared starter recipes, not 200 yet. Add and verify more recipes before advertising the app as having 200+ recipes.
- Add your own app icon, screenshots, privacy policy, content rating, and Data safety disclosures before publishing.
- Recipe cost estimates are indicative and vary by location and ingredient prices.

## Health feature note
The BMI calculator is for adults only and is an informational screening aid, not a diagnosis.
Do not use adult BMI categories for children/teens or during pregnancy. The suggested healthy
weight interval is based on adult BMI 18.5–24.9 and should not be treated as an individual
medical target. Seek professional advice for personal nutrition or weight-management plans.
