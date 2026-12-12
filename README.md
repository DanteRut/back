Churmeev Dmitriy assigned to @DIChurmeev 3 weeks ago
Churmeev Dmitriy
Churmeev Dmitriy @DIChurmeev started a thread on the diff 3 weeks ago
src/main/java/ru/unison/aggregator/controller/UserController.java  0 → 100644
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;
import ru.unison.aggregator.common.IpAddress;
import ru.unison.aggregator.dto.CreateUserRequest;
import ru.unison.aggregator.dto.CreateUserResponse;
import ru.unison.aggregator.dto.ResetPasswordResponse;
import ru.unison.aggregator.dto.UpdateUserRequest;
import ru.unison.aggregator.dto.UserDto;
import ru.unison.aggregator.security.AuthenticatedUser;
import ru.unison.aggregator.service.UserService;

/** Пользователи и роли. Только администратор — та же проверка, что в требованиях, п. 5.4. */
@RestController
@RequestMapping("/api/users")
Churmeev Dmitriy
Churmeev Dmitriy
@DIChurmeev
3 weeks ago
Developer
/api/ задается во всех запросах. Может стоит указать в проперти context-path ?

Reply…
Churmeev Dmitriy
Churmeev Dmitriy @DIChurmeev started a thread on the diff 3 weeks ago
src/main/java/ru/unison/aggregator/repository/UserRepository.java  0 → 100644

    /**
     * Логин — корпоративная почта, регистр не важен (в базе уникальный индекс по lower(login)).
     *
     * <p>Имена параметров указаны явно: Spring Data сопоставляет их с {@code :login}
     * по метаданным класса, а они есть, только если компилятор получил {@code -parameters}.
     * Полагаться на флаг сборки в коде, который должен работать везде, нельзя — без него
     * запрос падает на старте контекста.
     */
    @Query("select u from User u where lower(u.login) = lower(:login)")
    Optional<User> findByLoginIgnoreCase(@Param("login") String login);

    @Query("select count(u) from User u where u.role = :role and u.active = true")
    long countActiveByRole(@Param("role") Role role);

    List<User> findAllByOrderByFullNameAsc();
Churmeev Dmitriy
Churmeev Dmitriy
@DIChurmeev
3 weeks ago
Developer
Возможно сейчас пользователей будет не много, но что произойдет если будет тысячи записей?

Reply…
Churmeev Dmitriy
Churmeev Dmitriy @DIChurmeev started a thread on the diff 3 weeks ago
src/main/java/ru/unison/aggregator/dto/CreateUserRequest.java  0 → 100644
package ru.unison.aggregator.dto;
Churmeev Dmitriy
Churmeev Dmitriy
@DIChurmeev
3 weeks ago
Developer
Рекомендую придерживаться структуры проекта по функциональности. В будущем могут быть сотни (и более) dto классов и хранить их в одном пакете dto может быть крайне не удобно для навигации по проекту. Предлагаю посмотреть в сторону "луковой" или "гексагональной" архитектуры

Reply…
Churmeev Dmitriy
Churmeev Dmitriy @DIChurmeev started a thread on the diff 3 weeks ago
src/main/resources/db/migration/V1__users_and_sessions.sql  0 → 100644
-- Пользователи, сессии и журнал операций.

create table users
Churmeev Dmitriy
Churmeev Dmitriy
@DIChurmeev
3 weeks ago
Developer
В миграции придерживаются рекомендации, чтобы разделять создание таблиц в разных файлах. Так каждый файл миграции отвечает за отдельную таблицу, что может упростить и обезопасить миграцию

Reply…
Churmeev Dmitriy
Churmeev Dmitriy @DIChurmeev started a thread on the diff 3 weeks ago
src/main/java/ru/unison/aggregator/service/SessionService.java  0 → 100644
        sessions.findByTokenHash(SecureTokens.sha256Hex(rawToken))
                .ifPresent(s -> s.revoke(Instant.now()));
    }

    /** Отзывает все сессии пользователя, кроме текущей. */
    @Transactional
    public int closeOtherSessions(Long userId, Long keepSessionId) {
        return sessions.revokeAllExcept(userId, keepSessionId, Instant.now());
    }

    @Transactional
    public int closeAllSessions(Long userId) {
        return sessions.revokeAll(userId, Instant.now());
    }

    @Transactional(readOnly = true)
Churmeev Dmitriy
Churmeev Dmitriy
@DIChurmeev
3 weeks ago
Developer
В нашем случае действительно нужны транзакции даже для чтения?

Reply…
Churmeev Dmitriy
Churmeev Dmitriy @DIChurmeev started a thread on the diff 3 weeks ago
src/main/java/ru/unison/aggregator/service/UserService.java  0 → 100644
    public UserService(UserRepository users, PasswordEncoder encoder, SessionService sessions,
                       AuditService audit, MailService mail) {
        this.users = users;
        this.encoder = encoder;
        this.sessions = sessions;
        this.audit = audit;
        this.mail = mail;
    }

    @Transactional(readOnly = true)
    public List<UserDto> list() {
        return users.findAllByOrderByFullNameAsc().stream().map(UserDto::of).toList();
    }

    @Transactional
    public CreateUserResponse create(CreateUserRequest request, Long actorId, String ip) {
Churmeev Dmitriy
Churmeev Dmitriy
@DIChurmeev
3 weeks ago
Developer
UpdateUserRequest в нашем случае это dto, которое используется как request для rest запроса. И сервис который отвечает за свою функциональность становится зависим от него. Если в будущем запрос будет изменять это может повлиять на другой слой архитектуры, еще возможно в будущем этот сервис будет вызываться не в результате вызова rest (например по kafka). На практике для таких сервисов создают свои классы



1. По префиксу /api в эндпоинтах
Принял, сделаю через server.servlet.context-path: /api.
2. По производительности UserRepository
По пункту UserRepository — «а что будет на тысячах записей?»: нашёл две недоработки: в findByLoginIgnoreCase обе стороны обёрнуты в lower(), поэтому функциональный индекс не используется, а это самый частый запрос  (каждый вход); и список отдаёт сущности, из-за чего читается password_hash и появится N+1 с первой связью. Исправлю сравнением с нормализованным параметром и проекцией в запросе. + Сделаю лимит выборки, хотя сейчас ожидается 50 человек, но если кейс решать взять в эксплуатацию, то, думаю, будет смысл добавить пагинацию .
3. По структуре проекта и пакетам
По структуре согласен, в спешке писал и не хватало времени грамотно пакеты продумать, структуру планирую ближе к гексагональной, когда будет время дополнительное, займусь рефакторингом.
4. По валидации параметров
Ок сделаю.
5. По транзакциям на чтение
«Нужны ли транзакции даже для чтения?». - да, но не для всех методов . readOnly = true дает одно соединение из пула до конца метода, от этого идут оптимизации, например, dirty checking становится не нужен держит границу для ленивых связей:  защита от LazyInitializationException при маппинге в DTO .
Транзакции для чтения не нужны, если: 1 . Если между действиями в методе нет бизнес-логики, требующей атомарности этих запросов в бд. 2. Если есть большой запрос, который будет долго держать соединение из пула - тут лучше через пагинацию без транзакции или с короткими транзакциями. 3. Дальше еще можно представить схожие сценарии, например, если у нас между простыми запросами в бд есть долгие вычисления/ потенциально долгие api запросы.
6. По архитектуре DTO и бизнес-логике
«UpdateUserRequest — это dto, сервис становится зависим от него»: проанализировал и получается, что проверки существуют только на транспорте, поэтому вызов не из REST их обойдет; null «не менять» = «очистить»; emailSent в ответе — понятие канала, а не домена. + UserService возвращает ChannelDto, то есть зависит от DTO чужой фичи. Исправлю доменными типами с инвариантами в конструкторе, sealed-изменениями вместо nullable и доменным результатом.
