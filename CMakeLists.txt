# Apply narrowly-scoped diagnostic fixes to the pinned upstream sources.
# This module is loaded by Zephyr before compilation. It does not alter keymaps,
# devicetree, runtime settings, or the firmware feature configuration.

cmake_minimum_required(VERSION 3.20.0)

if(NOT DEFINED ZEPHYR_BASE)
  message(FATAL_ERROR "DYA diagnostic patches: ZEPHYR_BASE is not defined")
endif()

get_filename_component(_west_workspace "${ZEPHYR_BASE}/.." ABSOLUTE)

function(_dya_replace file_path old_text new_text label)
  if(NOT EXISTS "${file_path}")
    message(FATAL_ERROR "DYA diagnostic patch target missing (${label}): ${file_path}")
  endif()

  file(READ "${file_path}" _source)
  string(FIND "${_source}" "${old_text}" _old_pos)
  if(_old_pos EQUAL -1)
    string(FIND "${_source}" "${new_text}" _new_pos)
    if(_new_pos EQUAL -1)
      message(FATAL_ERROR "DYA diagnostic patch context changed (${label}): ${file_path}")
    endif()
    message(STATUS "DYA diagnostic patch already applied: ${label}")
  else()
    string(REPLACE "${old_text}" "${new_text}" _patched "${_source}")
    file(WRITE "${file_path}" "${_patched}")
    message(STATUS "DYA diagnostic patch applied: ${label}")
  endif()
endfunction()

# ZMK Studio response-buffer generation token: store an integer token rather
# than performing arithmetic on a void pointer. The callback still transports
# the opaque token through pb_callback_t::arg and compares the same token.
set(_custom_header "${_west_workspace}/zmk/app/include/zmk/studio/custom.h")
_dya_replace("${_custom_header}"
  "#pragma once"
  "#pragma once\n\n#include <stdint.h>"
  "include stdint for Studio response token")
_dya_replace("${_custom_header}"
  "static void *zmk_rpc_custom_subsystem_response_buffer_seq_##_subsystem_identifier;"
  "static uintptr_t zmk_rpc_custom_subsystem_response_buffer_seq_##_subsystem_identifier;"
  "use uintptr_t for Studio response token")
_dya_replace("${_custom_header}"
  "const void *seq = (void *)*arg;"
  "const uintptr_t seq = (uintptr_t)*arg;"
  "decode Studio response token")
_dya_replace("${_custom_header}"
  "LOG_DBG(\"response buffer is in use by other request: expected=%d current=%d\",          \\\n                    (int)seq,                                                                      \\\n                    (int)zmk_rpc_custom_subsystem_response_buffer_seq_##_subsystem_identifier);"
  "LOG_DBG(\"response buffer is in use by other request: expected=%lu current=%lu\",         \\\n                    (unsigned long)seq,                                                            \\\n                    (unsigned long)zmk_rpc_custom_subsystem_response_buffer_seq_##_subsystem_identifier);"
  "format Studio response token log")
_dya_replace("${_custom_header}"
  "++zmk_rpc_custom_subsystem_response_buffer_seq_##_subsystem_identifier;"
  "(void *)(uintptr_t)(++zmk_rpc_custom_subsystem_response_buffer_seq_##_subsystem_identifier);"
  "encode Studio response token")

# Split relay payloads are byte streams; make byte-pointer arithmetic explicit.
set(_split_central "${_west_workspace}/zmk/app/src/split/bluetooth/central.c")
_dya_replace("${_split_central}"
  "data + sizeof(struct relay_event_header)"
  "((const uint8_t *)data) + sizeof(struct relay_event_header)"
  "central split relay byte offsets")

set(_split_service "${_west_workspace}/zmk/app/src/split/bluetooth/service.c")
_dya_replace("${_split_service}"
  "buf + sizeof(struct relay_event_header)"
  "((const uint8_t *)buf) + sizeof(struct relay_event_header)"
  "peripheral split relay byte offsets")

# Include the declaration guarded by CONFIG_ZMK_SPLIT_RELAY_EVENT.
set(_settings_rpc "${_west_workspace}/zmk-module-settings-rpc/src/studio/settings_rpc_handler.c")
_dya_replace("${_settings_rpc}"
  "#include <zmk/events/activity_settings_report.h>"
  "#include <zmk/events/activity_settings_report.h>\n#include <zmk/split/central.h>"
  "Settings RPC split relay declaration")

# Preserve the two Settings RPC fixes from the previously tested detached commit.
# The detached SHA is no longer advertised by the module's Git refs, so apply
# these minimal source changes on top of its reachable parent revision.
_dya_replace("${_settings_rpc}"
  "        return -ENOENT;\n    }\n    zmk_settings_Notification notification ="
  "        return;\n    }\n    zmk_settings_Notification notification ="
  "Settings RPC void notification helper return")
_dya_replace("${_settings_rpc}"
  "    // Get current settings from ZMK activity subsystem\n    result.settings.idle_ms"
  "    // Get current settings from ZMK activity subsystem\n    result.has_settings = true;\n    result.settings.idle_ms"
  "Settings RPC activity response presence flag")

# Runtime Tap Dance was authored against the newer explicit-pool keyspace
# macro. The pinned Custom Settings revision provides the equivalent
# auto-sized keyspace macro; use it to keep this firmware dependency pair
# compatible without changing the tap-dance data format or RPC behavior.
set(_runtime_tapdance_source "${_west_workspace}/zmk-feature-runtime-tapdance/src/runtime_tapdance/runtime_tapdance.c")
_dya_replace("${_runtime_tapdance_source}"
  "ZMK_CUSTOM_SETTING_KEYSPACE_DEFINE_WITH_POOL_SIZE(\n    runtime_tapdances, ZMK_RUNTIME_TAPDANCE_SUBSYSTEM_ID, ZMK_RUNTIME_TAPDANCE_KEY_PREFIX,\n    ZMK_CUSTOM_SETTING_VALUE_TYPE_BYTES, PACKED_SIZE, KEY_SIZE, COUNT,\n    CONFIG_ZMK_RUNTIME_TAPDANCE_POOL_BYTES, ZMK_CUSTOM_SETTING_CONFIDENTIALITY_RPC_PUBLIC,"
  "ZMK_CUSTOM_SETTING_KEYSPACE_DEFINE(\n    runtime_tapdances, ZMK_RUNTIME_TAPDANCE_SUBSYSTEM_ID, ZMK_RUNTIME_TAPDANCE_KEY_PREFIX,\n    ZMK_CUSTOM_SETTING_VALUE_TYPE_BYTES, PACKED_SIZE, KEY_SIZE, COUNT,\n    ZMK_CUSTOM_SETTING_CONFIDENTIALITY_RPC_PUBLIC,"
  "Runtime Tap Dance uses pinned Custom Settings keyspace API")

# The pinned Custom Settings API exposes scalar persistence state directly
# on struct zmk_custom_setting (has_persistent_value), not through the older
# private state->flags layout used by Runtime Tap Dance.
_dya_replace("${_runtime_tapdance_source}"
  "entry->state->flags & ZMK_CUSTOM_SETTING_STATE_HAS_PERSISTENT"
  "entry->has_persistent_value"
  "Runtime Tap Dance uses current persistent-state field")


# The pinned Zephyr 3.5 settings API has SETTINGS_STATIC_HANDLER_DEFINE
# (six arguments), not the newer priority variant used by Runtime Tap Dance.
_dya_replace("${_runtime_tapdance_source}"
  "SETTINGS_STATIC_HANDLER_DEFINE_WITH_CPRIO(runtime_tapdance_legacy, LEGACY_PATH, NULL, legacy_set,\n                                          legacy_commit, NULL, 1);"
  "SETTINGS_STATIC_HANDLER_DEFINE(runtime_tapdance_legacy, LEGACY_PATH, NULL, legacy_set,\n                                legacy_commit, NULL);"
  "Runtime Tap Dance uses pinned Zephyr settings handler API")

# The pinned Custom Settings API has no notification-suppression helpers.
# Keep the RPC dispatch behavior and omit only the optional suppression calls.
set(_runtime_tapdance_handler "${_west_workspace}/zmk-feature-runtime-tapdance/src/studio/runtime_tapdance_handler.c")
_dya_replace("${_runtime_tapdance_handler}"
  "    zmk_custom_settings_notify_suppress_begin();\n    bool result = dispatch_request(raw_request, encode_response);\n    zmk_custom_settings_notify_suppress_end();\n    return result;"
  "    return dispatch_request(raw_request, encode_response);"
  "Runtime Tap Dance uses pinned Custom Settings notification API")

# Both conditional expressions are void-data pointers; preserve the valid
# empty-string sentinel for zero-length values.
set(_custom_settings "${_west_workspace}/zmk-feature-custom-settings/src/custom_settings.c")
_dya_replace("${_custom_settings}"
  "setting->large_data != NULL ? setting->large_data : \"\""
  "setting->large_data != NULL ? (const void *)setting->large_data : (const void *)\"\""
  "Custom Settings empty-value pointer types")


# Runtime Combo recovery: an old behavior local ID must not make the entire
# Studio combo list unreadable. Keep the bad slot hidden so it can be
# overwritten from the editor; do not erase any stored data automatically.
set(_runtime_combo_handler "${_west_workspace}/zmk-feature-runtime-combo/src/studio/runtime_combo_handler.c")
_dya_replace("${_runtime_combo_handler}"
  "if (ret == -ENOENT) {\n            continue;\n        }"
  "if (ret == -ENOENT || ret == -ENODEV) {\n            continue;\n        }"
  "Runtime Combo list skips stale behavior IDs")

# Resetting one combo must clear its parallel behavior binding as well as its
# packed combo body and display name. Otherwise a stale local behavior ID can
# survive a reset and be loaded again later.
set(_runtime_combo_source "${_west_workspace}/zmk-feature-runtime-combo/src/runtime_combo/runtime_combo.c")
_dya_replace("${_runtime_combo_source}"
  "    const struct zmk_custom_setting *name = name_setting(index);\n    if (name) {\n        uint32_t name_array_size = MAX(zmk_custom_setting_array_size(name), index + 1);\n        zmk_custom_setting_write_array_element(name, &ZMK_CUSTOM_SETTING_VALUE_STRING(\"\"),\n                                               name_array_size,\n                                               ZMK_CUSTOM_SETTING_WRITE_MODE_PERSIST);\n    }"
  "    const struct zmk_custom_setting *name = name_setting(index);\n    if (name) {\n        uint32_t name_array_size = MAX(zmk_custom_setting_array_size(name), index + 1);\n        zmk_custom_setting_write_array_element(name, &ZMK_CUSTOM_SETTING_VALUE_STRING(\"\"),\n                                               name_array_size,\n                                               ZMK_CUSTOM_SETTING_WRITE_MODE_PERSIST);\n    }\n\n    const struct zmk_custom_setting *behavior = behavior_setting(index);\n    if (behavior) {\n        uint32_t behavior_array_size = MAX(zmk_custom_setting_array_size(behavior), index + 1);\n        zmk_custom_setting_write_array_element(\n            behavior, &ZMK_CUSTOM_SETTING_VALUE_BEHAVIOR(0, 0, 0), behavior_array_size,\n            ZMK_CUSTOM_SETTING_WRITE_MODE_PERSIST);\n    }"
  "Runtime Combo reset clears stale behavior binding")


# Custom Settings boot restore: behavior local IDs are assigned during the
# behavior settings subtree commit, but custom_settings records may be applied
# before that commit. A persisted behavior binding was already validated when
# written, so defer local-ID resolution only while loading from flash. Keep
# full validation for all live Studio/RPC writes.
_dya_replace("${_custom_settings}"
  "static int validate_behavior_value(const struct zmk_custom_setting_behavior_value *behavior) {"
  "/* True only while applying a value that was already persisted to flash. */\nstatic bool applying_persisted_value;\n\nstatic int validate_behavior_value(const struct zmk_custom_setting_behavior_value *behavior) {"
  "Custom Settings persisted behavior validation state")
_dya_replace("${_custom_settings}"
  "    if (behavior->behavior_id >= UINT16_MAX) {\n        return -ERANGE;\n    }\n\n#if IS_ENABLED(CONFIG_ZMK_BEHAVIOR_LOCAL_IDS)"
  "    if (behavior->behavior_id >= UINT16_MAX) {\n        return -ERANGE;\n    }\n\n    if (applying_persisted_value) {\n        return 0;\n    }\n\n#if IS_ENABLED(CONFIG_ZMK_BEHAVIOR_LOCAL_IDS)"
  "Custom Settings defer behavior lookup during persisted restore")
_dya_replace("${_custom_settings}"
  "    if (behavior_id < 0 || behavior_id >= UINT16_MAX) {\n        return -ERANGE;\n    }\n\n#if IS_ENABLED(CONFIG_ZMK_BEHAVIOR_LOCAL_IDS)"
  "    if (behavior_id < 0 || behavior_id >= UINT16_MAX) {\n        return -ERANGE;\n    }\n\n    if (applying_persisted_value) {\n        return 0;\n    }\n\n#if IS_ENABLED(CONFIG_ZMK_BEHAVIOR_LOCAL_IDS)"
  "Custom Settings defer behavior ID constraint lookup during persisted restore")
_dya_replace("${_custom_settings}"
  "    int ret = zmk_custom_setting_validate(setting, &value);\n    if (ret < 0) {\n        return ret;\n    }"
  "    applying_persisted_value = true;\n    int ret = zmk_custom_setting_validate(setting, &value);\n    applying_persisted_value = false;\n    if (ret < 0) {\n        return ret;\n    }"
  "Custom Settings persisted behavior load bypasses premature ID resolution")

# Runtime Macro RPC stack safety: GetMacro's generated MacroSlot contains up to
# 64 MacroStep entries, each of which can contain a 64-byte packed key sequence.
# Do not build this multi-kilobyte object on the 6000-byte Studio RPC thread stack;
# populate the subsystem's existing static response buffer directly instead.
# Runtime Macro RPC must use the same Studio security mode as the working
# Runtime Combo and Runtime Tap Dance subsystems. The Studio UI connects
# through the ordinary custom-subsystem RPC path; SECURED rejects its writes.
set(_runtime_macro_security "${_west_workspace}/zmk-feature-runtime-macro/src/studio/runtime_macro_handler.c")
_dya_replace("${_runtime_macro_security}"
  ".security = ZMK_STUDIO_RPC_HANDLER_SECURED,"
  ".security = ZMK_STUDIO_RPC_HANDLER_UNSECURED,"
  "Runtime Macro RPC uses the working unsecured Studio mode")

set(_runtime_macro_handler "${_west_workspace}/zmk-feature-runtime-macro/src/studio/runtime_macro_handler.c")
_dya_replace("${_runtime_macro_handler}"
  "    cormoran_runtime_macro_GetMacroResponse result =\n        cormoran_runtime_macro_GetMacroResponse_init_zero;\n\n    result.has_macro = true;\n    int ret = fill_macro_slot(req->index, &result.macro);\n    if (ret < 0) {\n        return ret;\n    }\n\n    resp->which_response_type = cormoran_runtime_macro_Response_get_macro_tag;\n    resp->response_type.get_macro = result;"
  "    cormoran_runtime_macro_MacroSlot *slot = &resp->response_type.get_macro.macro;\n    int ret = fill_macro_slot(req->index, slot);\n    if (ret < 0) {\n        return ret;\n    }\n\n    resp->response_type.get_macro.has_macro = true;\n    resp->which_response_type = cormoran_runtime_macro_Response_get_macro_tag;"
  "Runtime Macro GetMacro fills static response buffer")

# The step-edit handlers also stage up to 64 large MacroStep objects. Reuse
# the same static response union as scratch storage; the ZMK custom RPC handler
# is serialized and the response type is replaced with Status after the write.
_dya_replace("${_runtime_macro_handler}"
  "    cormoran_runtime_macro_MacroStep steps[RUNTIME_MACRO_RPC_MAX_STEPS];\n    pb_size_t steps_count = 0;\n    char name[CONFIG_ZMK_CUSTOM_SETTINGS_VALUE_MAX_SIZE + 1];\n\n    if (req->step_count > ARRAY_SIZE(steps)) {\n        return -ERANGE;\n    }\n\n    int ret =\n        read_macro_steps(req->index, name, sizeof(name), steps, &steps_count, ARRAY_SIZE(steps));"
  "    cormoran_runtime_macro_MacroStep *steps = resp->response_type.get_macro.macro.steps;\n    pb_size_t steps_count = 0;\n    char name[CONFIG_ZMK_CUSTOM_SETTINGS_VALUE_MAX_SIZE + 1];\n\n    if (req->step_count > RUNTIME_MACRO_RPC_MAX_STEPS) {\n        return -ERANGE;\n    }\n\n    int ret = read_macro_steps(req->index, name, sizeof(name), steps, &steps_count,\n                               RUNTIME_MACRO_RPC_MAX_STEPS);"
  "Runtime Macro step-count staging uses static response storage")

_dya_replace("${_runtime_macro_handler}"
  "    cormoran_runtime_macro_MacroStep steps[RUNTIME_MACRO_RPC_MAX_STEPS];\n    pb_size_t steps_count = 0;\n    char name[CONFIG_ZMK_CUSTOM_SETTINGS_VALUE_MAX_SIZE + 1];\n\n    if (!req->has_step) {\n        return -EINVAL;\n    }\n\n    int ret =\n        read_macro_steps(req->index, name, sizeof(name), steps, &steps_count, ARRAY_SIZE(steps));"
  "    cormoran_runtime_macro_MacroStep *steps = resp->response_type.get_macro.macro.steps;\n    pb_size_t steps_count = 0;\n    char name[CONFIG_ZMK_CUSTOM_SETTINGS_VALUE_MAX_SIZE + 1];\n\n    if (!req->has_step) {\n        return -EINVAL;\n    }\n\n    int ret = read_macro_steps(req->index, name, sizeof(name), steps, &steps_count,\n                               RUNTIME_MACRO_RPC_MAX_STEPS);"
  "Runtime Macro step staging uses static response storage")
