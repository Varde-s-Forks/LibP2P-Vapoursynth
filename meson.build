project('LibP2P', ['cpp'],
    license: 'LGPL2.1+',
    default_options: ['buildtype=release', 'b_ndebug=if-release', 'cpp_std=c++14', 'strip=true'],
    meson_version: '>=0.64.0',
    version: '1.0'
)

libs = []

sources = [
    'src/vs_plugin.cpp'
]

libp2p_inc = include_directories('submodules/libp2p')
vs_inc = include_directories('submodules/vapoursynth/include')

with_simd = false
libp2p_cppflags = ['-std=c++14']
if host_machine.cpu_family() == 'x86_64'
    libp2p_cppflags += '-DP2P_SIMD'
    with_simd = true
endif

libs += static_library('p2p_main',
    [
        'submodules/libp2p/p2p_api.cpp',
        'submodules/libp2p/v210.cpp',
        'submodules/libp2p/simd/cpuinfo_x86.cpp',
        'submodules/libp2p/simd/p2p_simd.cpp',
    ],
    include_directories: libp2p_inc,
    cpp_args: libp2p_cppflags
)

if with_simd
    libs += static_library('p2p_sse41', 'submodules/libp2p/simd/p2p_sse41.cpp',
        include_directories: libp2p_inc,
        cpp_args: libp2p_cppflags + ['-msse4.1']
    )
endif

py = import('python').find_installation(pure: false)

shared_module('p2p', sources,
    include_directories: ['src', libp2p_inc, vs_inc],
    link_with: libs,
    install: true,
    install_dir: py.get_install_dir() / 'vapoursynth/plugins',
    gnu_symbol_visibility: 'hidden'
)
