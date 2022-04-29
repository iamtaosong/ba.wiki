 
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
  crypto_key = "key"
  version    = 1
}

resource "google_kms_crypto_key" "crypto-key" {
  name     = "test-attestor-key"
  key_ring = ""
  purpose  = "ASYMMETRIC_SIGN"
  # rotation_period = "86400s"

  version_template {
    algorithm = "RSA_SIGN_PKCS1_4096_SHA512"
  }

  lifecycle {
    prevent_destroy = true
  }
}
 
 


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

 
}