# Media Upload, Storage, Access and Private/Public Separation Model

**Status:** `DECIDED`

## Media Classes

| Class | Access | Public URL |
|-------|--------|------------|
| Public Portfolio | Published + moderated | Allowed via policy |
| Private Consultation Media | Grant only | Prohibited |
| Complaint Evidence | Case scope | Prohibited |
| Safety Evidence | Case scope | Prohibited |
| Verification Documents | Internal verification | Prohibited |
| Identity evidence | High-risk workflow | Prohibited |

## Upload Authorisation Flow

1. Client requests upload permission from API
2. Backend validates actor, role, scope, purpose, entity
3. Temporary upload grant issued
4. Client uploads to object storage
5. Client confirms completion; backend registers metadata and attachment

## Prohibited Media Access Behaviours

1. Unrestricted public URL for private consultation image
2. Portfolio ingestion of consultation attachment without new upload
3. Upload without purpose validation

