project(
    'cib',
    'cpp',
    version: '0.1.0',
    license: 'BSL-1.0',
    meson_version: '>=1.1.0',
    default_options: [
        'cpp_std=c++23',
        'warning_level=3',
    ],
)

cib_inc = include_directories('include')

# --- Dependencies from subprojects ---

stdx_sub        = subproject('cpp-std-extensions')
stdx_dep         = stdx_sub.get_variable('stdx_dep')

mp11_sub        = subproject('mp11')
mp11_dep         = mp11_sub.get_variable('mp11_dep')

fmt_sub = subproject('fmt', default_options: ['fmt_tests=false', 'fmt_header_only=true'])
fmt_dep          = fmt_sub.get_variable('fmt_header_only_dep')

concurrency_sub = subproject('cpp-baremetal-concurrency')
concurrency_dep  = concurrency_sub.get_variable('concurrency_dep')

async_sub       = subproject('cpp-baremetal-senders-and-receivers')
async_dep        = async_sub.get_variable('async_dep')

# --- Sub-library declarations (all header-only) ---

cib_match_dep = declare_dependency(
    include_directories: cib_inc,
    dependencies: [stdx_dep],
)

cib_interrupt_dep = declare_dependency(
    include_directories: cib_inc,
    dependencies: [mp11_dep, concurrency_dep, stdx_dep],
)

cib_lookup_dep = declare_dependency(
    include_directories: cib_inc,
    dependencies: [stdx_dep],
)

cib_log_dep = declare_dependency(
    include_directories: cib_inc,
    dependencies: [stdx_dep],
)

cib_nexus_dep = declare_dependency(
    include_directories: cib_inc,
    dependencies: [stdx_dep],
)

cib_msg_dep = declare_dependency(
    include_directories: cib_inc,
    dependencies: [async_dep, mp11_dep, cib_log_dep, cib_lookup_dep, cib_match_dep, stdx_dep],
)

cib_log_fmt_dep = declare_dependency(
    include_directories: cib_inc,
    dependencies: [cib_log_dep, fmt_dep, stdx_dep],
)

cib_log_binary_dep = declare_dependency(
    include_directories: cib_inc,
    dependencies: [cib_log_dep, cib_msg_dep, concurrency_dep, stdx_dep],
)

cib_flow_dep = declare_dependency(
    include_directories: cib_inc,
    dependencies: [mp11_dep, cib_log_dep, cib_nexus_dep, stdx_dep],
)

cib_seq_dep = declare_dependency(
    include_directories: cib_inc,
    dependencies: [cib_flow_dep, cib_log_dep, cib_nexus_dep, stdx_dep],
)

# Omnibus dependency — pulls in everything
cib_dep = declare_dependency(
    include_directories: cib_inc,
    dependencies: [
        cib_flow_dep,
        cib_interrupt_dep,
        cib_log_dep,
        cib_log_binary_dep,
        cib_log_fmt_dep,
        cib_lookup_dep,
        cib_match_dep,
        cib_msg_dep,
        cib_nexus_dep,
        cib_seq_dep,
        stdx_dep,
    ],
)

# String catalog for binary logging (cmake/string_catalog.cmake). Meson has no
# functions, so a user repeats gen_str_catalog() as three steps:
#   lib     = static_library(..., dependencies: cib_log_binary_dep)
#   undefs  = custom_target(input: lib, command: [find_program('nm'), '-uC', '@INPUT@'], capture: true, ...)
#   strings = custom_target(input: undefs, output: ['strings.cpp', 'strings.json', 'strings.xml'],
#                           command: [cib_python, cib_gen_str_catalog, '--input', '@INPUT@',
#                                     '--cpp_output', '@OUTPUT0@', '--json_output', '@OUTPUT1@',
#                                     '--xml_output', '@OUTPUT2@'], depend_files: cib_gen_str_catalog_files)
# and links strings[0] with lib. Decode with python/cib/log_decode.py and strings.json.
cib_python = find_program('python3', native: true)
cib_gen_str_catalog = files('python/cib/gen_str_catalog.py')
cib_gen_str_catalog_files = files('python/cib/gen_str_catalog.py', 'python/cib/gen_utils.py')
