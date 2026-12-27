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

# The pinned ZMK/Zephyr 3.5 Kconfig parser predates configdefault.
# chipper_left.conf already sets MAIN_STACK_SIZE=2048 explicitly, so remove
# only the upstream fallback stanza; preserve the effective stack size.
set(_custom_settings_kconfig "${_west_workspace}/zmk-feature-custom-settings/Kconfig")
_dya_replace("${_custom_settings_kconfig}"
  "configdefault MAIN_STACK_SIZE\n    default 2048\n\n"
  ""
  "Custom Settings removes unsupported configdefault (explicit board stack retained)")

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

set(_runtime_tapdance_source "${_west_workspace}/zmk-feature-runtime-tapdance/src/runtime_tapdance/runtime_tapdance.c")

# The pinned Zephyr 3.5 settings API has SETTINGS_STATIC_HANDLER_DEFINE
# (six arguments), not the newer priority variant used by Runtime Tap Dance.
_dya_replace("${_runtime_tapdance_source}"
  "SETTINGS_STATIC_HANDLER_DEFINE_WITH_CPRIO(runtime_tapdance_legacy, LEGACY_PATH, NULL, legacy_set,\n                                          legacy_commit, NULL, 1);"
  "SETTINGS_STATIC_HANDLER_DEFINE(runtime_tapdance_legacy, LEGACY_PATH, NULL, legacy_set,\n                                legacy_commit, NULL);"
  "Runtime Tap Dance uses pinned Zephyr settings handler API")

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
