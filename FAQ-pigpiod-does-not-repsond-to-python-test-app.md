 pigpiod does not repsond to python test app #2
Closed
jonasdagefoerde opened this Issue on 12 Jun 2014 · 10 comments
None yet
No milestone
No one—
Notifications

You're receiving notifications because you modified the open/close state.
4 participants
@jonasdagefoerde @joan2937 @lucentbeam @jugg1es
Lock issue
@jonasdagefoerde
jonasdagefoerde commented on 12 Jun 2014

Hi Joan,
I installed the latest pigpio (via cloned repo) on my RPi with Raspbian linux and Python 3.2. After installation

make
make install
python3.2 setup.py install

I can successfully run (with all tests passing):

sudo ./x_pigpio

When I start the demon (sudo pigpiod) and try to open a socket in Python, I get a timeout (after some waiting):

>>> s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
>>> s.connect(('localhost', 8888))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
socket.error: [Errno 110] Connection timed out

Running pigpio.start() returns with the standard error message (and hints) after the timeout. I have no idea why this happens and pigpiod is not answering.
I ensured that the port 8888 is available before running pigpiod and that it is listened at after starting pigpiod.

Best
Jonas
