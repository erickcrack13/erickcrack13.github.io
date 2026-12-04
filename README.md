### Notes from the KYC queue

I wire FaceOnLive into onboarding flows and spend most days reading its results. These are my working notes, split into what it handles and what I still look at myself.

| What I use it for | Where I still check by hand |
|---|---|
| Selfie plus ID document, matched and checked in one request | Very old documents with faded print or worn photos |
| Passports, national IDs, driver licences, residence permits | Glare, cropped edges and dim rooms |
| Liveness checks that turn away a photo of a photo or a screen replay | Identical twins, where the face match cannot settle it |
| Face match between the selfie and the document portrait | Anything sitting close to the pass line |
| AML, PEP and sanctions screening during signup | Name hits that may belong to a different person |

Most of my time goes into the API and SDK on web and mobile, and into the retry screens that tell people how to retake a bad photo. Manual review stays in the loop on purpose. A good flow sends the odd cases to a person instead of forcing a yes or no.

FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=erickcrack13)