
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