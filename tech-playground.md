Room for (crazy) ideas to implement after V1.0

# Message Bus
```C++
template<typename IdType>
struct Type_id_gen_base {
	protected:
		static Msg_type _next_id() {
			static IdType c = 1;
			return c++;
		}
};

template<typename IdType, class T>
struct Type_id_gen : Type_id_gen_base<IdType> {
	static IdType id() {
		static const IdType t = _next_id();
		return t;
	}
};

////////////////

using Msg_type = uint32_t;

template<class T>
Msg_type type(const T&) {
	return Type_id_gen<T>::id();
}


template<class T>
class Mailbox {
	public:
		void put(const T&);
		
		auto pop()        -> T;
		bool empty()const -> bool;
		
	private:
		// magic
};


class Mailbox_ref {
	public:
		template<T>
		Mailbox_ref(Mailbox<T>& mb) {
			arg_type = type(T);
			put_ptr = [&mb](const void* arg){mb.put(*static_cast<const T*>(arg));
		}
	
		template<class T>
		void put(const T& arg) {
			INVARIANT(arg_type==type(arg), "bad stuff!");
			put_ptr(&arg);
		}

	private:
		using Put_ptr = std::function<void(const void*)>; // TODO: faster alternative?
		
		Msg_type arg_type;
		Put_ptr  put_ptr;
};

class MessageBus {
	public:
		template<typename Msg, typename... Args>
		void send(Args&&... args) {
			send<Msg>(Msg{std::forward<Args>(args)...});
		}
		
		template<typename Msg>
		void send(Msg msg) {
			auto& mbs = _mailoxes[type(msg)];
			
			for(auto& mb : mbs) {
				mb.put(args);
			}
		}
		
	private:
		using Mailboxes = std::vector<Mailbox>;
		
		std::vector<Mailboxes> _mailoxes; //TODO: vector of vector alternative?
		
}

////////////////////////

struct Move {
	vec2 direction;
	float speed_precentage;
};

...

bus.send<Move>(vec2(1,0), 0.6);

...
```