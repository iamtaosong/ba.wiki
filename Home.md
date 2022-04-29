Welcome to the ba wiki!


On Fri, 29 Apr 2022 at 13:08, tao song <iamtaosong@googlemail.com> wrote:

resource "google_binary_authorization_attestor" "attestor" {
  name = "gke-attestor-01"
  attestation_authority_note {
    note_reference = google_container_analysis_note.note.name
    public_keys {
      id = data.google_kms_crypto_key_version.version.id
      pkix_public_key {
        public_key_pem      = data.google_kms_crypto_key_version.version.public_key[0].pem
        signature_algorithm = data.google_kms_crypto_key_version.version.public_key[0].algorithm
      }
    }
  }
}


resource "google_container_analysis_note" "note" {
  name = "test-attestor-note"
  attestation_authority {
    hint {
      human_readable_name = "Attestor Note"
    }
  }
}

output "ksm-version" {
  value = data.google_kms_crypto_key_version.version.id
}

data "google_kms_crypto_key_version" "version" {
  crypto_key = "projects/yhcr-sbx-phm-bia1a--bia-core/locations/europe-west2/keyRings/dev-keyring-001/cryptoKeys/test-attestor-key"
  version    = 1
}

resource "google_kms_crypto_key" "crypto-key" {
  name     = "test-attestor-key"
  key_ring = "projects/yhcr-sbx-phm-bia1a--bia-core/locations/europe-west2/keyRings/dev-keyring-001"
  purpose  = "ASYMMETRIC_SIGN"
  # rotation_period = "86400s"

  version_template {
    algorithm = "RSA_SIGN_PKCS1_4096_SHA512"
  }

  lifecycle {
    prevent_destroy = true
  }
}

# resource "google_binary_authorization_policy" "policy" {
#   admission_whitelist_patterns {
#     name_pattern = "gcr.io/google_containers/*"
#   }

#   default_admission_rule {
#     evaluation_mode  = "ALWAYS_ALLOW"
#     enforcement_mode = "ENFORCED_BLOCK_AND_AUDIT_LOG"
#   }

#   cluster_admission_rules {
#     cluster                 = "us-central1-a.prod-cluster"
#     evaluation_mode         = "REQUIRE_ATTESTATION"
#     enforcement_mode        = "ENFORCED_BLOCK_AND_AUDIT_LOG"
#     require_attestations_by = [google_binary_authorization_attestor.attestor.name]
#   }
# }

# resource "google_binary_authorization_policy" "whitelist_policy" {
#   # default_admission_rule {
#   #   evaluation_mode         = "REQUIRE_ATTESTATION"
#   #   enforcement_mode        = "ENFORCED_BLOCK_AND_AUDIT_LOG"
#   #   require_attestations_by = [google_binary_authorization_attestor.attestor.name]
#   # }

#   default_admission_rule {
#     evaluation_mode  = "ALWAYS_DENY"
#     enforcement_mode = "ENFORCED_BLOCK_AND_AUDIT_LOG" //DRYRUN_AUDIT_LOG_ONLY
#   }

#   admission_whitelist_patterns {
#     name_pattern = "gcr.io/google_containers/*"
#   }

#   global_policy_evaluation_mode = "ENABLE"
# }


locals {
  project_admission_whitelist_patterns = [
    {
      name_pattern = "gcr.io/google_containers/"
    },
    {
      name_pattern = "gcr.io/google_containers/"
    }
  ]
  enforcement_mode = "DRYRUN_AUDIT_LOG_ONLY"
  evaluation_mode  = "ALWAYS_DENY"

  cluster_admission_rules = [
    {
      cluster                 = " europe-west2-a.prod-cluster"
      evaluation_mode         = "REQUIRE_ATTESTATION"
      enforcement_mode        = "ENFORCED_BLOCK_AND_AUDIT_LOG"
      require_attestations_by = ["projects/yhcr-sbx-phm-bia1a--bia-core/attestors/gke-attestor-01"]
    }
    # {
    #   cluster                 = "us-central1-a.prod-cluster2"
    #   evaluation_mode         = "REQUIRE_ATTESTATION"
    #   enforcement_mode        = "ENFORCED_BLOCK_AND_AUDIT_LOG"
    #   require_attestations_by = ["projects/yhcr-sbx-phm-bia1a--bia-core/attestors/gke-attestor-01"]
    # }
  ]
  namespace_admission_rules = []
}

resource "google_binary_authorization_policy" "whitelist_policy" {

  default_admission_rule {
    evaluation_mode  = local.evaluation_mode
    enforcement_mode = local.enforcement_mode
  }
  global_policy_evaluation_mode = "DISABLE"

  dynamic "admission_whitelist_patterns" {
    for_each = local.project_admission_whitelist_patterns
    content {
      name_pattern = admission_whitelist_patterns.value.name_pattern
    }
  }

  dynamic "cluster_admission_rules" {
    for_each = local.cluster_admission_rules
    content {
      cluster                 = cluster_admission_rules.value.cluster
      evaluation_mode         = cluster_admission_rules.value.evaluation_mode
      enforcement_mode        = cluster_admission_rules.value.enforcement_mode
      require_attestations_by = cluster_admission_rules.value.require_attestations_by
      // [google_binary_authorization_attestor.attestor.name]
    }
  }

  # dynamic "kubernetes_namespace_admission_rules" {
  #   for_each = local.namespace_admission_rules
  #   content {
  #     cluster                 = cluster_admission_rules.value.cluster
  #     evaluation_mode         = cluster_admission_rules.value.evaluation_mode
  #     enforcement_mode        = cluster_admission_rules.value.enforcement_mode
  #     require_attestations_by = [google_binary_authorization_attestor.attestor.name]
  #   }
  # }
}

# ATTESTOR_NAME=gke-attestor-01
# ATTESTATION_PROJECT_ID=yhcr-sbx-phm-bia1a--bia-core
# IMAGE_TO_ATTEST=eu.gcr.io/yhcr-sbx-phm-bia1a--bia-core/nginx_webapp@sha256:edaeb7d328444496ce43425ef35cd299a2bd45acb466865c79c057910fffbe16
# ATTESTOR_PROJECT_ID=yhcr-sbx-phm-bia1a--bia-core
# KMS_KEY_PROJECT_ID=yhcr-sbx-phm-bia1a--bia-core
# KMS_KEY_LOCATION=europe-west2
# KMS_KEYRING_NAME=dev-keyring-001
# KMS_KEY_NAME=test-attestor-key
# KMS_KEY_VERSION=1

# # gcloud container binauthz create-signature-payload \
# #     --artifact-url="${IMAGE_TO_ATTEST}" > /tmp/generated_payload.json


#  gcloud beta container binauthz attestations sign-and-create \
#     --project="${ATTESTATION_PROJECT_ID}" \
#     --artifact-url="${IMAGE_TO_ATTEST}" \
#     --attestor="${ATTESTOR_NAME}" \
#     --attestor-project="${ATTESTOR_PROJECT_ID}" \
#     --keyversion-project="${KMS_KEY_PROJECT_ID}" \
#     --keyversion-location="${KMS_KEY_LOCATION}" \
#     --keyversion-keyring="${KMS_KEYRING_NAME}" \
#     --keyversion-key="${KMS_KEY_NAME}" \
#     --keyversion="${KMS_KEY_VERSION}"

# gcloud container binauthz attestations list\
#     --project="${ATTESTATION_PROJECT_ID}"\
#     --attestor="projects/${ATTESTOR_PROJECT_ID}/attestors/${ATTESTOR_NAME}"\
#     --artifact-url="${IMAGE_TO_ATTEST}"



#     //cloudkms.googleapis.com/v1/projects/yhcr-sbx-phm-bia1a--bia-core/locations/europe-west2/keyRings/dev-keyring-001/cryptoKeys/test-attestor-key/cryptoKeyVersions/1
#     //cloudkms.googleapis.com/v1/projects/yhcr-sbx-phm-bia1a--bia-core/locations/europe-west-2/keyRings/dev-keyring-001/cryptoKeys/test-attestor-key/cryptoKeyVersions/1