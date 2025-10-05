
project('example_gtk_application', 'cpp', version: 'v1.0.0', default_options: ['cpp_std=c++17'], meson_version: '>=1.1')


local_pkgconfig = meson.current_source_dir() / 'lib/usr/lib/x86_64-linux-gnu/pkgconfig'
run_command('sh', '-c', 'export PKG_CONFIG_PATH=' + local_pkgconfig + ':$PKG_CONFIG_PATH', check: false)

# Define dependencies we want

local_lib_dir = meson.current_source_dir() / 'lib/usr/lib/x86_64-linux-gnu'
local_include_dir = meson.current_source_dir() / 'lib/usr/include'
gtk_dep = dependency('gtk+-2.0')

###
# Project definition
###
sources = files(
    './src/main.cpp'
)

include_dirs = include_directories(
  './src/include/',
  './lib/usr/include/gtk-2.0',
  './lib/usr/include/gtk-unix-print-2.0'
)

executable('example_gtk_application', 
    sources, 
    include_directories: include_dirs, 
    dependencies: [gtk_dep],
    cpp_args: ['-static-libstdc++'],
    link_args: ['-static-libstdc++', '-L' + local_lib_dir, '-Wl,-rpath,' + local_lib_dir]
)
