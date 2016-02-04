#!/usr/bin/env python
#
# $Id$

from setuptools import setup, Extension
from distutils.command import config, clean
import cPickle, glob, os, sys

pcap_config = {}
pcap_cache = 'config.pkl'


INCLUDE_DIRS = [r'C:\wpdpack\Include', 'C:\wpdpack\Include\pcap','C:\Anaconda3\envs\py2.7\include']
INCLUDE_DIRS += [r"C:\Users\steve.kyle\AppData\Local\Programs\Common\Microsoft\Visual C++ for Python\9.0\VC\include"]
INCLUDE_DIRS += [r"C:\Users\steve.kyle\AppData\Local\Programs\Common\Microsoft\Visual C++ for Python\9.0\WinSDK\Include"]

LIB_DIRS = [r'C:\Anaconda3\envs\py2.7\libs']
LIB_DIRS += [r'C:\wpdpack\Lib\x64']
LIB_DIRS += [r'C:\Users\steve.kyle\AppData\Local\Programs\Common\Microsoft\Visual C++ for Python\9.0\WinSDK\Lib\x64']
LIB_DIRS += [r'C:\Users\steve.kyle\AppData\Local\Programs\Common\Microsoft\Visual C++ for Python\9.0\VC\lib\amd64']
LIB_DIRS += [r'C:\pypcap', 'C:\pypcap\build']
LIB_DIRS += [r'C:\Anaconda3\envs\py2.7\Library\bin']

def findfile(name, path):
    """Search path or path list for file name"""
    if isinstance(path, str):
        path = [path]
    for p in path:
        for root, dirs, files in os.walk(p):
            if name in files:
                return os.path.join(root, name)
    return None




class config_pcap(config.config):
    description = 'configure pcap paths'
    user_options = [ ('with-pcap=', None,
                      'path to pcap build or installation directory') ]
    
    def initialize_options(self):
        config.config.initialize_options(self)
        self.dump_source = 0
        #self.noisy = 0
        self.with_pcap = None

    def _write_config_h(self, cfg):
        # XXX - write out config.h for pcap_ex.c
        d = {}
        #if finfile('pcap-int.h', INCLUDE_DIRS) is not None:
        d['HAVE_PCAP_INT_H'] = 1
        
        #if finfile('pcap.h', INCLUDE_DIRS) is not None:
        d['HAVE_PCAP_FILE'] = 1
        
        #if os.path.exists(os.path.join(cfg['include_dirs'][0], 'pcap-int.h')):
        #    d['HAVE_PCAP_INT_H'] = 1
        print(findfile('pcap.h', INCLUDE_DIRS))
        buf = open(os.path.join(cfg['include_dirs'][0], 'pcap.h')).read()
        if buf.find('pcap_file(') != -1:
            d['HAVE_PCAP_FILE'] = 1
        if buf.find('pcap_compile_nopcap(') != -1:
            d['HAVE_PCAP_COMPILE_NOPCAP'] = 1
        if buf.find('pcap_setnonblock(') != -1:
            d['HAVE_PCAP_SETNONBLOCK'] = 1
        f = open('config.h', 'w')
        for k, v in d.iteritems():
            f.write('#define %s %s\n' % (k, v))
    
    def _pcap_config(self, dirs=[ None ]):
        cfg = {}
        cfg['include_dirs'] = ['C:\wpdpack\Include', 'C:\wpdpack\Include\pcap','C:\Anaconda3\envs\py2.7\include']
        cfg['include_dirs'] += ["C:\Users\steve.kyle\AppData\Local\Programs\Common\Microsoft\Visual C++ for Python\9.0\VC\include"]
        cfg['include_dirs'] += ["C:\Users\steve.kyle\AppData\Local\Programs\Common\Microsoft\Visual C++ for Python\9.0\WinSDK\Include"]

        cfg['library_dirs'] = [ 'C:\wpdpack\Lib\x64', 'C:\Anaconda3\envs\py2.7\libs']
        #cfg['libraries'] = [ 'wpcap', 'iphlpapi' ]
        cfg['extra_compile_args'] = [ '-DWIN32', '-DWPCAP' ]
        self._write_config_h(cfg)
        return cfg
								


    
    def run(self):
        #config.log.set_verbosity(0)
        cPickle.dump(self._pcap_config([ self.with_pcap ]),
                     open(pcap_cache, 'wb'))
        self.temp_files.append(pcap_cache)

class clean_pcap(clean.clean):
    def run(self):
        clean.clean.run(self)
        if self.all and os.path.exists(pcap_cache):
            print "removing '%s'" % pcap_cache
            os.unlink(pcap_cache)

if len(sys.argv) > 1 and sys.argv[1] == 'build':
    try:
        pcap_config = cPickle.load(open(pcap_cache))
    except IOError:
        print >>sys.stderr, 'run "%s config" first!' % sys.argv[0]
        sys.exit(1)

pcap = Extension(name='pcap',
                 sources=[ 'pcap.c', 'pcap_ex.c' ],
                 include_dirs=INCLUDE_DIRS,
                 library_dirs=LIB_DIRS,
                 libraries= [ 'wpcap', 'iphlpapi' ],
                 extra_compile_args=pcap_config.get('extra_compile_args', ''))

pcap_cmds = { 'config':config_pcap, 'clean':clean_pcap }

setup(name='pcap',
      version='1.1',
      author='Dug Song',
      author_email='dugsong@monkey.org',
      url='http://monkey.org/~dugsong/pypcap/',
      description='packet capture library',
      cmdclass=pcap_cmds,
      ext_modules = [ pcap ])

